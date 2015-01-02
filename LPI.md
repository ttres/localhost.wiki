# Definition
TODO write about
# Study material
TODO write about
# Study résumé
LPIC Level 1 = LPI 101 + LPI 102

* LPI 101 (90 minutes limit, 60 questions)
    * Topic 101: system architecture (_3_)
        1. determine and configure hardware settings (__2__)
        1. boot the system (__3__)
        1. change runlevels and shut down or reboot system (__3__)
    * Topic 102: [[Linux]] installation and package management (_5_)
        1. design hard disk layout (__2__)
        1. install a boot manager (__2__)
        1. manage shared libraries (__1__)
        1. use [[Debian]] package management (__3__)
        1. use RPM and YUM package management (__3__)
    * Topic 103: GNU and [[Unix]] commands (_8_)
        1. work in the command line (__4__)
        1. process text streams using filters (__3__)
        1. perform basic file management (__4__)
        1. use streams, pipes, and redirects (__4__)
        1. create, monitor, and kill processes (__4__)
        1. modify process execution priorities (__2__)
        1. search text files using regular expressions (__2__)
        1. perform basic file editing operations using _vi_ or _vim_ (__3__)
    * Topic 104: devices, [[Linux]] filesystems, and the Filesystem Hierarchy Standard (FHS) (_8_)
        1. create partitions and filesystems (__2__)
        1. maintain the integrity of filesystems (__2__)
        1. control filesystem mounting and unmounting (__3__)
        1. set and view disk quotas (__1__)
        1. manage file permissions and ownership (__3__)
        1. create and change hard and symbolic links (__2__)
        1. find system files and place files in the correct location (__2__)

## System architecture (topic 101.1)
### Objective 1: Determine and Configure Hardware Settings
* BIOS must configure
    * Date and time
    * Disks and boot devices

`cat /proc/interrupts` to check how resources are used

Reporting your hardware
* _lsmod_: displays all the information available about currently loaded modules;
* _lsdev_: displays information about your system's hardware (interrupt addresses, I/O ports);
* _lspci_: displays information about your system's PCI buses and installed devices.

Manipulating modules
* _lsmod_: for each kernel module loaded, display its name, size, use count, and a list of other referring modules;
* _insmod_: insert a module into the running kernel;
* _rmmod_: remove modules from the running kernel;
* _modinfo_: display information about a module;
* _modprobe_: wrapper around _insmod_ (load modules along with their prerequisites) and _rmmod_);

Device management definitions
* _sysfs_: RAM-based filesystem; exports kernel data structures to user space;
* _udev_: a process that uses _sysfs_ to get info about the hardware and creates dynamic device files;
* D-Bus: application that uses _sysfs_ to implement a message bus daemon;
* _hald_: a daemon process that maintains a database of connected devices to the system.

## On the Exam
> p. 28: should be familiar with the general configuration requirements and layout of the BIOS configuration screens for a typical PC.

> p. 30: should know how to examine a running Linux system's resources assignments using the `/proc` filesystem.

Answer: `cat /proc/{interrupts,dma,ioports}`

## Change runlevels and shut down or reboot system (topic 101.2 and 101.3)
### Objective 2: Boot the system
Boot loaders:
* LILO
* GRUB

Kernel parameters list: https://www.kernel.org/doc/Documentation/kernel-parameters.txt

Kernel options/parameters can be passed on the kernel command line; module options are specified in `/etc/modules.conf`. Messages and logs are displayed on the system console, and can be viewed using the `dmesg` command. _Syslog_ messages can be found in `/var/log/messages`.

## Objective 3: Change the runlevels and shut down or reboot system
The _init_ process starts all other processes and place the system in the correct runlevel.

Typical runlevels:
* 0: halt;
* 1,s,S: single-user (or maintenance) mode; network, web servers and file sharing are not started;
* 2: multiuser mode; default runlevel on Debian-based systems; without NFS or X Window on RedHat-based systems;
* 3: multiuser mode; default runlevel on RedHat-based systems, without X Window; not used on Debian-based systems;
* 4: unused
* 5: multiuser mode; full multiuser on RedHat-based systems, with GUI login; not used on Debian-based systems;
* 6: reboot;

Single-User mode
* in GRUB, add '1' or 'single' to the end of the line that boots the kernel
* `init 1` (side effect: it gives no warning to logged-in users)

Overview of the `/etc` directory tree and the _init_ process
* `/etc`
    * `/rc.sysinit`: system initialization script for RedHat-based systems; changes to this file are lost on system upgrade
    * `/init.d/rcS`: system initialization script for Debian-based systems
    * `/rc.local`: script called after all other _init_ scripts (only on RedHat-based systems); changes on this file are *not* lost in an upgrade
    * `/rc`: script used to change between runlevels (only on RedHat-based systems)
    * `/init.d`: contain individual startup/shutdown scripts for each service on the system
    * `/rc0.d` through `/rc6.d`: contains symbolic/soft links to the scripts in the `/etc/init.d` directory

Setting the default runlevel

----
Book last page viewed: 48 (ch. 4)