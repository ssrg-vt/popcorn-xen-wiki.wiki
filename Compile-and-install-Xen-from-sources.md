Note: There is a script to automate this procedure [here](https://github.com/olivierpierre/xen-install).

## Introduction

This document explains how to download, compile and install Xen. The goal is to have an environement to modify and try new Xen versions. So, using the regular Xen versions present in the repositories of Linux distributions is not feasible, because these are just the binaries. Moreover, these are often old Xen version. For example with Ubuntu 14.04 comes Xen 4.4. Here we compile the latest version, Xen 4.7 at the time this document is being written.
This was done on the following system: _Ubuntu 14.04 64 bits_.

A lot of the informations contained here are taken from here:

http://wiki.xenproject.org/wiki/Compiling_Xen_From_Source.

Note that a VirtualBox VM containing an environment such as the one we obtain at the end of this guide is available here:

https://drive.google.com/open?id=1wiuS-N2MtjlhhIGFFeRDBG_5ZxB0dAhIGQ35SjP-SXI. 

The root password on this system is `a`.

## Compilation and installation in VirtualBox

All the steps can be done in a VirtualBox VM. Nevertheless, this VM should not have a graphical interface as there may be some problems between Xen and the VirtualBox video drivers. Of course, you can also do this in a native environment.

### Prerequisite Debian packages

First update your system and install the prerequisite packages:
```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install build-essential git python-dev bin86 bcc iasl uuid-dev \
libncurses5-dev libglib2.0-dev libpixman-1-dev libaio-dev libssl-dev libyajl-dev \
libc6-dev-i386 texinfo pandoc markdown transfig libnl-cli-3-dev libnl-3-200 \
libnl-cli-3-200 libnl-3-dev gettext libfdt-dev multiboot wget libpci-dev liblzma-dev
```

### Downloading Xen sources

Using git we get the last version of Xen:
```
cd ~
git clone git://xenbits.xen.org/xen.git
```

### Compiling Xen

First, switch to the stable branch. In xen source folder:
```
git checkout -b stable-4.7
```

Then, edit the file `Config.mk` at the root of Xen sources, set value of line `debug ?= x` to `y` or `n` if you want to compile Xen with debug information or not. At the end of this file, also set `CONFIG_TESTS ?= x` to `n`.

Then, in the xen source folder:
```
./configure <profiling options> make -j<your number of cpus+1> install
```

Note that you can set some profiling options at compile time. Note also that they add some overhead. The profiling options are:
- `lock_profile=y` for lock profiling information using the `xenlockprof` program shipped with Xen.
- `perfc=y perfc_arrays=y` for various performance counters available using the `xenperf` program, also shipped with Xen.

One-liner for easy copy-paste:
```
# Without perf options:
./configure && make -j`grep -c '^processor' /proc/cpuinfo` install
# With perf ooptions:
./configure && lock_profile=y perfc=y perfc_arrays=y make -j`grep -c '^processor' /proc/cpuinfo` install
```

After this finishes, some manual steps are needed. First, Update the dynamic linker path and the debian services initialization system:
```
sudo ldconfig
sudo update-rc.d xencommons defaults 19 18
sudo update-rc.d xendomains defaults 21 20
sudo update-rc.d xen-watchdog defaults 22 23
```

Next, set up the xen virtual file system mount at boot time. Add to `/etc/fstab` the following line:
```
none /proc/xen xenfs defaults,nobootwait 0 0
```

The ```noobootwait``` option is quite important here if you want to alternatively boot Xen and regular Linux (because regular Linux does not know how to mount xenfs and will hang).

Then, set up grub to start into Xen by default and update grub configuration:
```
sudo mv /etc/grub.d/20_linux_xen /etc/grub.d/09_linux_xen
sudo update-grub
```

Finally, reboot. You can check Xen is actually running by listing the active domains:
```
sudo xl list
Name ID Mem VCPUs State Time(s)
Domain-0 0 3915 4 r----- 13.8
```

## VCPU hotplug problems

With paravirtualization, VCPUs can be added and removed with this command:
```
sudo xl vcpu-set <domain name> <number of vcpus>
```

If you can remove VCPUs but not add VCPUs, try the following: edit or create the file `/etc/udev/rules.d/cpu-online.rules` to:
```
SUBSYSTEM=="cpu",ACTION=="add",RUN+="/bin/sh -c '[ ! -e /sys$devpath/online ] || echo 1 > /sys$devpath/online'"
```

Source: http://wiki.xen.org/wiki/Paravirt_Linux_CPU_Hotplug.