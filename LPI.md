# Definition
This page contains a summary for the LPI 101 and 102 study materials. It was created and updated during my exam preparation term.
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

### Objective 3: Change the runlevels and shut down or reboot system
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

Setting the default runlevel: _init_ reads the `/etc/inittab` config file

Determining your system's runlevel: use the `runlevel` command

Changing runlevels with `init` and `telinit`: `init n`, where 'n' is the desired runlevel

## Linux installation and package management (topic 102)
### Objective 1: design a hard disk layout
Factors that influence the choice of a disk layout plan:
* the amount of disk space
* the size of the system
* what the system will be used for
* how and where backups will be performed

Mount point: a directory where the filesystem partition will hook; should exist;

Superblock: a block on each filesystem that contains metadata information about the filesystem layout (type, size, and status); equivalent to [[Microsoft]] FAT;

MBR (master boot record): a small program that contains information about your hard disk partitions and loads the OS
* backup: `dd if=/dev/hda of=~/mbr.txt count=1 bs=512`
* restore: `dd if=~/mbr.txt of=/dev/hda count=1 bs=512`

Partition layout
* backup: `sfdisk -d /dev/hda > partition_backup.txt`
* restore: `sfdisk /dev/hda < partition_backup.txt`

### Objective 2: install a boot manager
Starting Linux consists of the following two basic phases:

1. run the boot loader from the boot device
1. launch the Linux kernel and start processes

LILO: load the Linux kernel into memory an start it
* the boot loader: program intended to find and load a kernel
* the lilo command: install and configure the LILO boot loader

Booting GRUB: a certain sequence of commands are expected

2. `root` _device_
2. `kernel` _filename [options]_
2. `initrd` _filename_
2. `boot`

For example, the following sequence would boot a stock Red Hat 8.0 system with _/boot_ on _/dev/hda1_ and _/_ on _/dev/hda2_:

1. grub> **root (hd0,0)**
1. grub> **kernel /vmlinuz-2.4.18-14 ro root=/dev/hda2**
1. grub> **initrd /initrd-2.4.18-14.img**
1. grub> **boot**

### Objective 3: manage shared libraries
The `ldd` command could be used to display shared libraries required by a program.

The `LD_LIBRARY_PATH` environment variable can be used to set paths where shared libraries are available.

The `ld.so.conf` file contains libraries paths to include in the `/etc/ld.so.cache` index. The command `ldconfig` is used to manage this index.

### Objective 4: use Debian package management
Debian package names have three common elements:
* package name: short and descritive, multiple words are separated by hyphens
* version number: numeric, most in the form _major.minor.patchlevel_
* file extension: by default, _.deb_

`dpkg` is the original package management tool, and operates on _.deb_ files; `apt-get` uses packages names, obtaining them from a predefined source; `dselect` offers an interactive menu that allows admins to select from a list of available packages; `alien` allows the use of non-Debian packages, such as RPM format.

`dpkg`
* `-i package_file`: install the package contained in _package_file_
* `-l [pattern]`: display info for installed package names that match _pattern_
* `-r package`: remove everything for _package_
* `-s package`: report status for _package_
* `-S pattern`: search for filename matching _pattern_ from installed packages

`apt-get`
* options
    * `-d`: download, but do not install
    * `-s`: simulate a package change
    * `-y`: respond _yes_ to all prompts
* commands
    * `install`: install or upgrade packages by name
    * `remove`: remove specified packages
    * `update`: fetch a list of currently available packages
    * `upgrade`: upgrade a system's complete set of packages to current versions safely

### Objective 5: use RedHat package manager (RPM)
RPM packages have four common elements:
* name: short and descritive, multiple words are separated by hyphens
* version number: numeric, most in the form _major.minor.patchlevel_
* revision: a simple release number for the package
* architecture: one of _i386_, _i586_, _i686_, _athlon_, _alpha_, _ia64_, _ppc_, _sparc_, _noarch_

`rpm`
* modes
    * `-i`: install
    * `-U`: upgrade
    * `-e`: uninstall (erase)
    * `-q`: query
    * `-V`: verify

`yum` (Yellowdog Updater Modified)
* `install`
* `erase`
* `update`
* `list`
* `info`
* `search`

## GNU and Unix commands (topic 103)
### Objective 1: work on the command line
Shell variable basics
* `PS1` (prompt string 1): it is the content of the command prompt when _bash_ is ready to accept commands
* `PATH`: the list of all directories that hold commands or other programs to execute

Entering commands sequences: use the _command separator_ (';')

#### Command history and editing
Command history expansion designators:
* `!!` (bang-bang): refers to the most recent command
* `!n`: refers to command _n_ from the history
* `^string1^string2`: repeat the last command, replacing the first occurence of _string1_ with _string2_

Command substitution: use `$(command)` or _\`command\`_

Manpages:
* 1: user programs
* 2: system calls
* 3: library calls
* 4: special files (usually found in _/dev_)
* 5: file formats
* 6: games
* 7: miscellaneous
* 8: system administration

### Objective 2: process text stream using filters
`cat`, `cut` (print just a column of a file, separeted by TAB), `expand` (convert TAB to SPACE), `fmt` (format text to a specified width), `head`, `join` (join two files), `nl` (number the lines of files), `od` (dump files in octal and other formats), `paste` (paste together corresponding lines; similar to _join_), `pr` (convert text file into a paginated, columnar version, with headers and page fills), `sort`, `split`, `tac` (opposite of `cat`, prints text in reverse order), `tail`, `tr` (translate chars from one string to another), `unexpand` (convert SPACE to TAB), `uniq`, `wc`.

### Objective 3: perform basic file management
`bzip2`/`bunzip2` (compress and uncompress files), `cp`, `cpio` (create and extract archives), `dd` (convert and copies files; operates on block devices), `file` (determine the kind of file being queried), `find`, `gzip`/`gunzip`, `mkdir`, `mv`, `rm`, `rmdir`, `touch`.

File-naming wildcards (file globbing):
* *: match zero or more characters
* ?: match one character
* [characters]: match any single character listed
* [!characters]: match any single character other than listed
* [a-z]: match any single character from among the range listed
* [!a-z]: match any single character from among the characters not in the range listed
* {f1,f2,f3}, f{1,2,3}: create strings _f1_, _f2_ and _f3_

### Objective 4: use streams, pipes, and redirects
Standard I/O and default file descriptors:
* stdin: text input stream, attached to the keyboard, a.k.a _file descriptor 0_
* stdout: text output stream for normal program output, attached to the terminal, a.k.a _file descriptor 1_
* stderr: text output stream for errors or other information unrelated to the successful results, attached to the terminal, a.k.a _file descriptor 2_

Redirections
* `cmd > file` or `cmd 1> file`: send _stdout_ to _file_
* `cmd 2> file`: send _stderr_ to _file_
* `cmd > file 2>&1`: send _stdout_ and _stderr_ to _file_
* `cmd > file1 2> file2`: send _stdout_ to _file1_ and _stderr_ to _file2_
* `cmd < file`: receive _stdin_ from _file_
* `cmd >> file` or `cmd 1>> file`: append _stdout_ to _file_
* `cmd 2>> file`: append _stderr_ to _file_
* `cmd >> file 2>&1`: append _stdout_ and _stderr_ to _file_
* `cmd1 | cmd2`: pipe _stdout_ from _cmd1_ to _cmd2_
* `cmd1 2>&1 | cmd2`: pipe _stdout_ and _stderr_ from _cmd1_ to _cmd2_

`tee`: read from standard input and write both to one or more _files_ and to standard output

`xargs`: execute a command multiple times, appending the arguments found in the standard input

### Objective 5: create, monitor, and kill processes
Processes: have PID, UID, GID, PPID (parent PID) and environment; _init_ has PID 1;

Process monitoring

`ps`, `pstree` (display a hierarchical list of processes in a tree format), `top`, `free`, `uptime`.

Signaling active processes
* SIGHUP (1): hang up
* SIGINT (2): interrupt; stop running; Ctrl-C
* SIGKILL (9): kill; stop unconditionally and immediately
* SIGTERM (15): terminate, nicely if possible
* SIGTSTP (20): stop executing, ready to continue; Ctrl-Z
* SIGCONT (18): continue execution; used with `fg` or `bg` commands after stopping a process with Ctrl-Z

`kill` (sends a specific signal to processes), `bg` (place a process in the background), `fg` (place a process in the foreground), `jobs` (list the active jobs), `nohup` (run a command immune to hangups).

### Objective 6: modify process execution priorities
Nice:
* `nice`: from -20 to +19, the lower the number the higher the priority; only _root_ can raise the priority
* `renice`: same as `nice`, but for already running processes

With `nice`, a leading dash can indicate a nice number (e.g., -10), including a negative one with a second dash (e.g., --10). On the other hand, `renice` does not need the dash.

### Objective 7: search text files using regular expressions
Regular expression position anchors:
* ^: match at the beginning of a line
* $: match at the end of a line
* \<\>: match word boundaries

Regular expression POSIX character classes:
* [:alnum:]: alphanumeric [a-zA-Z0-9]
* [:alpha:]: alphabetic [a-zA-Z]
* [:blank:]: spaces or tabs
* [:cntrl:]: control characters
* [:digit:]: numeric digits [0-9]
* [:graph:]: any visible character
* [:lower:]: lowercase [a-z]
* [:print:]: noncontrol characters
* [:punct:]: punctuation characters
* [:space:]: whitespace
* [:upper:]: uppercase [A-Z]
* [:xdigit:]: hex digits [0-9a-fA-F]

Regular expression character sets:
* [abc]: single-character group, match any single character
* [a-z]: range, match any single character from among the range
* [^abc]: inverse match, match any single character not among the enclosed
* [^a-z]: inverse match, match any single character not among in the range
* . (dot): match any single character except a newline

Regular expression modifiers (for `grep` and `egrep`):
* * (asterisk): match zero or more of the single character that precedes it
* \?, ?: match zero or one instance of the preceding _regex_
* \+, +: match one or more instances of the preceding _regex_
* \{n,m\}, {n,m}: match a range of occurrences of the single character or _regex_ that precedes this construct; _{n}_ matches _n_ occurrences, _{n,}_ matches least _n_ occurrences, and _{n,m}_ matches any number of occurrences from _n_ to _m_, inclusively
* \|, |: alternation; match either the _regex_ specified before or after the vertical bar
* \(regex\), (regex): grouping; matches _regex_, but it can be modified as a whole and used in back references

`grep`, `sed`.

### Objective 8: perform basic file editing operations using _vi_
Vim reference: http://www.vim.org/

Identify command an insert modes, how to switch between them, and how to perform basic navigation and editing tasks.

## Devices, Linux filesystems, and the Filesystem Hierarchy Standard (Topic 104)
### Objective 1: create partitions and filesystems
_Filesystem_ definitions:
* the way files and directories are physically structured on a disk or other storage medium;
* the structure and contents of some storage medium.

Hard disk devices:
* _/dev/hda_: primary master IDE
* _/dev/hdb_: primary slave IDE
* _/dev/hdc_: secondary master IDE
* _/dev/hdd_: secondary slave IDE
* _/dev/sda_: first SCSI drive
* _/dev/sdb_: second SCSI drive (and so on)

Disk partitions:
* primary: limited to 4 partitions, one can be replaced with an _extended partition_, one may be marked _active_ so BIOS can select it for boot;
* extended: up to 12 _logical partitions_, cannot contain a filesystem, only one may exist on a single physical disk;
* logical: exist _within_ the extended partition, numbered from 5 to 16.

The root filesystem and mount points:
* _/_
    * _/bin_ and _/sbin_: required system binary programs; must be part of the _/_ partition
    * _/dev_: device files; must be part of the _/_ partition
    * _/etc_: configuration information used on boot; must be part of the _/_ partition
    * _/lib_: shared libraries; must be part of the _/_ partition
    * _/boot_: static files used by the boot loader
    * _/home_: user files
    * _/tmp_: temporary files
    * _/var_: log and variables files
    * _/usr_: user commands, source code and documentation

Managing partitions:
* `fdisk`: manipulate or display the partition table

Creating filesystems:
* `mkfs`: make a new filesystem

Creating swap partitions
* `mkswap`: prepare a partition for use as swap space

### Objective 2: maintain the integrity of filesystems
Monitoring free disk space and inodes:
* `df`: display overall disk utilization
    * `-h`: enable human readable format
    * `-i`: remaining inodes rather than the default disk space

Monitoring disk usage:
* `du`: display disk utilization information

Modifying a filesystem:
* `tune2fs`: modify tunable parameters on _ext2_ or _ext3_ filesystem
* `xfs_info`: print out information about XFS partitions

Checking and repairing filesystems:
* `fsck`: check filesystem for errors and optionally correct them
    * `e2image`: save critical _ext2_ filesystem data to a file (http://linux.about.com/library/cmd/blcmdl8_e2image.htm)
    * `dumpe2fs`: prints _ext2_ superblock and blocks group information for a filesystem (http://linux.about.com/library/cmd/blcmdl8_dumpe2fs.htm)
    * `debugfs`: iterative _ext2_ filesystem debugger (http://linux.about.com/library/cmd/blcmdl8_debugfs.htm)
* `xfs_metadump`: debugging tool that copies the metadata from an XFS filesystem to a file

### Objective 3: control filesystem mounting and unmounting
Manage the filesystem table:
* `/dev/fstab`: keeps mount points information, like
    * device: name, UUID or label
    * mount point: directory on which the filesystem is to be mounted
    * filesystem type: _ext{2-4}_, _swap_, _nfs_, _iso9660_, ...
    * mount options: comma-separated list of options
    * dump frequency: how often to dump each filesystem; usually set to __1__ for native, and __0__ for others
    * pass number for _fsck_
        * 1: for the root filesystem, check first
        * 2: to check afte those with a __1__
        * 0: not to check

Mount filesystems:
* `mount`: to mount filesystems into the filesystem hierarchy

### Objective 4: set and view disk quotas
### Objective 5: manage file permissions and ownership
### Objective 6: create and change hard and symbolic links
### Objective 7: find system files and place files in the correct location

----
Book last page viewed: 184 (ch. 7)