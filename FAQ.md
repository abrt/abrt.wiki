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
