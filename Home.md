# About
ABRT (Automatic Bug detection and Reporting Tool) is a set of tools to help users detect and report application crashes. It's main purpose is to ease the reporting process and finding a solution.  
The daemon and collection of tools handling crashes and monitoring logs for errors. Takes care of storing and processing of the crashes caught by various hooks.
## [Cockpit Project](http://cockpit-project.org/)
Cockpit is an interactive server admin interface, which helps administer the GNU / Linux server through a web browser.
This tool shows errors (catched by ABRT) with severity in log. Every error can be reported on this tool. If error/bug is reported, Bugzilla returns a link with information about what cause a crash and if issue should be fixed in the new version.  

[GitHub](https://github.com/cockpit-project/cockpit/wiki/Feature:-ABRT) 
 
## [Node Problem Detector](https://kubernetes.io/docs/tasks/debug-application-cluster/monitor-node-health/#node-problem-detector)
Node Problem Detector is a daemon which runs on each node, detects problems in node and reports it to apiserver. Node Problem Detector uses sub-daemon **AbrtAdaptor** for monitoring ABRT log messages and sending them further.  

[GitHub](https://github.com/kubernetes/node-problem-detector#problem-daemon)
# Content
### Information
- [Overview](https://github.com/abrt/abrt/wiki/overview)
- [Frequently Asked Questions](https://github.com/abrt/abrt/wiki/FAQ)

### ABRT
- [auto-reporting-tool](https://github.com/abrt/abrt/wiki/abrt-auto-reporting-tool)
- [Problems DBus API](https://github.com/abrt/abrt/wiki/ABRT-D-Bus-API)
- [Docker image experiments](https://github.com/abrt/abrt/wiki/ABRT-docker-image-experiments)
- [Local problem detection notification channels](https://github.com/abrt/abrt/wiki/ABRT-local-problem-detection-notification-channels)
- [Target groups](https://github.com/abrt/abrt/wiki/ABRT-target-groups)
- [Workflow](https://github.com/abrt/abrt/wiki/ABRT-workflow)  

### Development
- [Configuration](https://github.com/abrt/abrt/wiki/Configuration)
- [How we get patches for CentOS7](https://github.com/abrt/abrt/wiki/How-we-get-patches-for-CentOS7)
- [Analysing core dump files of containerized process](https://github.com/abrt/abrt/wiki/Analysing-core-dump-files-of-containerized-process)
- [Cpp plugin](https://github.com/abrt/abrt/wiki/CCpp-plugin)
- [Package releasing](https://github.com/abrt/abrt/wiki/Package-releasing)
- [pstore oops](https://github.com/abrt/abrt/wiki/pstore-oops)
- [systemd journal catalog messages](https://github.com/abrt/abrt/wiki/systemd-journal-catalog-messages)
- [Containers and chroots](https://github.com/abrt/abrt/wiki/Containers-and-chroots)

### Other
- [gnome abrt](https://github.com/abrt/abrt/wiki/gnome-abrt)
- [GUI Shortened Reporting](https://github.com/abrt/abrt/wiki/GUI-Shortened-Reporting)
- [Exploitability analysis](https://github.com/abrt/abrt/wiki/Exploitability-analysis)
- [Providing additional information for bug reports](https://github.com/abrt/abrt/wiki/Providing-additional-information-for-bug-reports)
