*This document goes over the ROS installation step-by-step using LXC/LXD containers, to not interfere with the user’s system.*

# Motivation (why use containers)

Installing ROS is a notoriously unpredictable process. While it *may* usually work fine on a fresh installation of Ubuntu, the same can not be said for systems that have seen more use. More annoyingly, when ROS installation fails, it can be very hard or almost impossible to fix the problem. Under extreme distress, the installer may panic and prompt the user to delete critical system packages. Finally, different versions of ROS have a hard time coexisting on the same system, and it is often easier to reinstall the operating system from scratch and install a new version than try to update ROS.

LXD circumvents all these problems by providing system containers. System containers allows you to emulate a full system with an arbitrary Linux distribution, in the same way that a virtual machine would. However, the performance is much better than a virtual machine, as a system container does not emulate hardware. They are an alternative from application containers like Docker, which run a single process per container. (see also: https://ubuntu.com/blog/lxd-vs-docker).

# ROS Versions

Before anything, the user should determine what version (or 'Distribution') of ROS they want. There are no guarantees of interoperability between ROS nodes from different distributions, so this choice should be made in accordance with the other ROS devices in use for the project. (official documentation: https://docs.ros.org/en/rolling/Releases.html)

ROS is mainly made for Ubuntu, although newer versions also support Windows 10. Clicking on the desired ROS distribution in the previous list will reveal the supported platforms, with specific versions.

In this guide, we will assume the user runs any Linux machine supporting LXD. The exact distribution and version are not important, as LXD will allow to create a container for the correct Linux distribution.
<br />
<br />
**Gather data:**  
Before anything else, determine the name of your computer's network interfaces:

    $ ip a
    1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
        valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host 
        valid_lft forever preferred_lft forever
    2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
        link/ether 18:66:da:06:09:4f brd ff:ff:ff:ff:ff:ff
        altname enp0s25
        inet6 fe80::abd1:3345:c6e9:cfff/64 scope link noprefixroute 
        valid_lft forever preferred_lft forever
    3: wlxa8637d2dae40: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
        link/ether a8:63:7d:2d:ae:40 brd ff:ff:ff:ff:ff:ff
        inet 130.190.38.46/22 brd 130.190.39.255 scope global dynamic noprefixroute wlxa8637d2dae40
        valid_lft 395sec preferred_lft 395sec
        inet6 fe80::5872:b001:7c23:ec70/64 scope link noprefixroute 
        valid_lft forever preferred_lft forever

In my case, I have:
- the loopback interface: `lo`
- an ethernet interface (name starting with 'e'): `eno1`
- a wireless interface (name starting with 'w'): `wlxa8637d2dae40` (more specifically, this is a Wi-Fi USB dongle)


# 1 - Setting up LXD

First, install LXD using snap.

    $ sudo snap install lxd

Then, initialize LXD. This command will give you many settings that you can change or leave as default if you wish

    $ lxd init

# 2 - Create an LXD profile
Creating an LXD profile is essential for your container. Important features managed by LXD profiles include networking configuration, storage configuration, display configuration (ability to run GUI applications from your container).

    $ lxc profile create my_profile
    $ lxc profile edit my_profile # do this to edit MANUALLY
    $ lxc profile edit my_profile < some_config_file # OR do this to use an existing config file

The first option will open up the profile configuration in your CLI text editor (nano, vim, vi). Here, you can configure the profile as you see fit, using online documentation, or you can use an existing one. Mine is heavily inspired from [this blogpost](https://ubuntu.com/blog/ros-development-with-lxd). Here it is, for inspiration:

    config:
    environment.DISPLAY: :0
    raw.idmap: both 1000 1000
    user.user-data: |
        #cloud-config
        runcmd:
        - 'sed -i "s/; enable-shm = yes/enable-shm = no/g" /etc/pulse/client.conf'
        - 'echo export PULSE_SERVER=unix:/tmp/.pulse-native | tee --append /home/ubuntu/.profile'
        packages:
        - x11-apps
        - mesa-utils
        - pulseaudio
    description: GUI LXD profile
    devices:
    PASocket:
        path: /tmp/.pulse-native
        source: /run/user/1000/pulse/native
        type: disk
    X0:
        path: /tmp/.X11-unix/X0
        source: /tmp/.X11-unix/X0
        type: disk
    eth0:
        nictype: macvlan
        parent: wlxa8637d2dae40 # REPLACE ME
        type: nic
    mygpu:
        type: gpu
    root:
        path: /
        pool: default
        type: disk
    name: my_profile

*If you encounter errors, verify that you copy pasted the file properly. Specifically, verify that indentation levels are correctly preserved.*
<br />
<br />
<br />
** Extensive explanations and tutorials can be found online, however here is the most important parts: **  

**Network:**  

`eth0` defines a network interface for the container. Here, we use a network driver called macvlan to connect the container's `eth0` interface to our host computer's wireless interface (`wlxa8637d2dae40`). **You HAVE TO replace 'wlxa8637d2dae40' with the name of the network interface you want to use.**

Your container will receive its own IP address directly on the host network, meaning that it can communicate directly with other devices on the same local network. In my case, this means the container can communicate using ROS with any ROS node running on the same (wireless) network as my main computer.

**GUI:**  

the elements in `user.user-data` and `X0` are recommended to run GUI applications from the container. Defining `mygpu` makes the dedicated GPU available to the container. For more details about configuring LXD for GUI applications, see [this blogpost](https://blog.simos.info/running-x11-software-in-lxd-containers/).

#### Further reading

official documentation: https://linuxcontainers.org/lxd/docs/master/profiles/  
In-depth GUI configuration: https://blog.simos.info/running-x11-software-in-lxd-containers/  
ROS-specific tutorial: https://ubuntu.com/blog/ros-development-with-lxd, https://ubuntu.com/blog/installing-ros-in-lxd

**After this, you have two options: use an existing container, or setup your own from scratch.**
# 3 - Option A: Create your own container

The `lxc launch` command will create and run a container. Make sure to choose the correct version of Ubuntu for the ROS distribution that you want to install. Here, we create an Ubuntu 22.04 container called "ros-humble-example", and using the profile "my_profile" that we created previously:

    $ lxc launch -p my_profile ubuntu:22.04 ros-humble-example

*Now, -technically-, you can already open a terminal in your container and start using it. However, there are still a few things you should do that will help you drastically. Don't skip them, you WILL save time in the long run!!! (https://xkcd.com/1205)*

# 3 - Option B: Use an existing container (Recommended)
Instead of creating a new container, you can use an existing image. If you have an image with everything you need already per-installed, this is definitely what you want to do.

## TODO

# 4 - Sharing files between your container and host
First, **navigate to the place where you want to create a shared folder**. Then, create the shared folder (here, I'll call it 'ros-container-shared'):

    mkdir ros-container-shared

Then, share it to your container. This will create a shared folder at `/home/ubuntu/share` inside the container.:

    lxc config device add ros-humble-example share disk source=[YOUR-ABSOLUTE-PATH]/ros-container-shared/ path=/home/ubuntu/share

[This post](https://ubuntu.com/blog/ros-development-with-lxd) also gives the following command, assuming a default single user Ubuntu installation. It makes it so the files's permissions are the same between your host and your container

    $ lxc config set ros-humble-example raw.idmap "both 1000 1000"

# 5 - Launching the container

At this point, the container should already be running. However, if this is not the case, you can start it:

    lxc start ros-humble-example

Then, you can run a terminal in the container with the following command:

    lxc exec ros2-humble-live -- sudo -iu ubuntu bash

You will use this command a lot, so **it is worth automating it** (for example, by [creating an alias](https://askubuntu.com/questions/1414/how-to-create-a-permanent-alias)).

# 6 - Checking that everything works

You can use `ls` to check that the shared folder has been created in the container. You can also use `ip a` and `ping` from the container to verify that the network interface works properly. 

# 7 - Installing ROS itself

Now that you have a working container, you can install ROS on it. As this is a completely fresh installation, you can simply follow the [official documentation](http://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).

# 8 - Installing VS Code (Recommended)

Since all ROS libraries are installed in the container, your IDE will only provide support for them if it runs from the container. Fortunately, you can [install and use VSCode](https://code.visualstudio.com/docs/setup/linux) (or your preferred IDE) directly from the container, since it supports GUI applications. There is also an [official VS Code extension for ROS](https://marketplace.visualstudio.com/items?itemName=ms-iot.vscode-ros).
