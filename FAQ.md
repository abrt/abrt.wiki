## Where ABRT stores the crashes?

- `/var/tmp/abrt`
- Prior to Fedora 18 these were stored in `/var/spool/abrt`


## What type of crashes can ABRT handle?

- C/C++
- Python
- Ruby
- Java
- Kernel
- X.Org


## What to do when ABRT is not able to catch the crash of my application?

- Make sure that following services are running:
  - abrtd
  - abrt-ccpp

  `$ service abrtd status && service abrt-ccpp status`

- If one of them is not running you can use the following command to restart both of them:

  `# service abrtd restart && service abrt-ccpp restart`

- If above doesn't help check `/var/log/messages` for error logs.
- By default ABRT won't handle crashes produced by 3rd party (unpackaged) software,
  for this to work read 'How to enable handling of unpackaged software'.


## How to enable handling of unpackaged software:
 - Edit `/etc/abrt/abrt-action-save-package-data.conf` and change `ProcessUnpackaged = no` to `ProcessUnpackaged = yes`

 `# sed -i 's/ProcessUnpackaged = no/ProcessUnpackaged = yes/' /etc/abrt/abrt-action-save-package-data.conf`


## How to enable handling of non-GPG signed software:
 - Edit `/etc/abrt/abrt-action-save-package-data.conf` and change `OpenGPGCheck = yes` to `OpenGPGCheck = no`

 `# sed -i 's/OpenGPGCheck = yes/OpenGPGCheck = no/' /etc/abrt/abrt-action-save-package-data.conf`


## How do I list crashes handled by ABRT?
 - Use either GUI application:
 `$ gnome-abrt`

 - or command line tool:
 `$ abrt-cli list`


## What is uReport?
 - uReport (microreport) is a JSON object representing a problem: binary crash, kerneloops, SELinux AVC denial,..
 These reports are designed to be small and completely anonymous which allows us to use them for automated reporting.

 You can read more at https://github.com/abrt/faf/wiki/uReport


## What is tainted kernel and why is my kernel tainted?
 - The Linux kernel maintains a "taint state" which indicates whether something happened to the running kernel that might caused a kernel error.
 - Common reasons include:
   - proprietary kernel module was loaded (P flag)
   - previous kernel error (kerneloops) occurred (D flag).
 - To get rid of the tainted kernel, you need to reboot your machine or stop
 loading proprietary modules.

 - ABRT respects these flags and won't allow reporting if one or more are in effect
 because kernel developers are usually not able
 to fix issues when the kernel is tainted.

 Complete list of taint flags:
```
  P - Proprietary module has been loaded.
  F - Module has been forcibly loaded.
  S - SMP with CPUs not designed for SMP.
  R - User forced a module unload.
  M - System experienced a machine check exception.
  B - System has hit bad_page.
  U - Userspace-defined naughtiness.
  D - Kernel has oopsed before
  A - ACPI table overridden.
  W - Taint on warning.
  C - modules from drivers/staging are loaded.
  I - Working around severe firmware bug.
  O - Out-of-tree module has been loaded.
```
  Source: http://git.kernel.org/?p=linux/kernel/git/torvalds/linux.git;a=blob;f=kernel/panic.c

## How to make ABRT collect more data about my package
If a program developer (or package maintainer) requires some specific information which ABRT is not collecting, he can write a custom ABRT hook which collects the required data for his program (package). 
Such hook can be run at a different time during the problem processing depending on how "fresh" the information has to be. It can be run:

1. at the time of the crash
2. at the time when user decides to analyse the problem (usually run gdb on it)
3. at the time of reporting

All you have to do is create a <somedescriptivename>.conf and place it to /etc/libreport/events.d/ from this template:

```bash
 EVENT=<EVENT_TYPE> [CONDITIONS]
    <whatever command you like>
```
The commands will execute with the current directory set to the problem directory (e.g: /var/spool/abrt/ccpp-2012-05-17-14:55:15-31664)

If you need to collect the data at the time of the crash you need to create a hook that will be run as a '''post-create''' event. 

```html
<div style="color: red;">WARNING: This runs with root privileges!</div>
```

```bash
EVENT=post-create component=binutils
        date > dateofcrash
```

- this hook will save the time to the file '''dateofcrash''' at the time when the crash is detected by ABRT

- a more realistic example: save the smart data when one of tools from udisks crashes

```bash
EVENT=post-create component=udisks
        which skdump >/dev/null 2>&1 || exit 0
        for f in /dev/[sh]d[a-z]; do
            test -e "$f" || continue
            skdump "$f"
            echo
        done >smart_data
```

If you want to collect the data at the time when the problem is being reported, then you need is to use a collect_<something> event type. Example:

```bash
EVENT=collect_syslog
        executable=`cat executable` &&
        base_executable=${executable##*/} &&
        grep -F -e "$base_executable" /var/log/messages | tail -999 >syslog
```

## Creating private bugzilla tickets:
To create a private bugzilla ticket, you have to specify the list of groups to restrict the access to. The tricky part is that it has to be the internal id of the group from bugzilla database. The list is not that easy to get, so to ease the pain, here it is:

| group name | group ID to use in the settings |
| ---------- |:-------------------------------:|
|Acer Confidential Group |group_94 | 
|Adaptec Confidential Group |group_147 |
|Amazon Confidential Group 	|group_76 | 
|AMD Confidential Group |group_68 | 
|ATI Confidential Group |group_144 |
|Broadcom Confidential Group |group_146 |
|EMC Confidential Group |group_106 |
|Emulex Confidential Group |group_150 |
|Fujitsu Confidential Group |group_50 | 
|Hitachi Confidential Group |group_83 | 
|HP Confidential Group |group_21 | 
|HPC Solution Confidential (internal) |group_183 |
|LSI Confidential Group |group_148 |
|Microsoft Confidential Group |group_249 |
|NetApp Confidential Group |group_108 |
|Nokia Siemens Confidential Group |group_119 |
|Nvidia Confidential Group |group_145 |
|Private Group (Bug is not viewable by public) |group_218 |
|Qlogic Confidential Group |group_149 |
|Red Hat Beta Program |group_15 | 
|Red Hat Development (internal) |group_12 | 
|Red Hat Directory and Security (internal) |group_80 | 
|Red Hat Employee (internal) |group_161 |
|Red Hat Enterprise Linux Public Beta |group_44 | 
|Red Hat Network Engineering (internal) |group_22 | 
|Red Hat Sustaining Engineering (internal) |group_48 | 
|RHEV Product Group |group_215 |
|Sun Confidential Group |group_93 | 
|Unisys Confidential Group |group_74 | 
|VMware Confidential Group |group_121 |