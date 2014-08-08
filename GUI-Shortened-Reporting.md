This page deals with design of Shortened Reporting in [ABRT GUI](https://github.com/abrt/gnome-abrt).

Shortened Reporting is described at [ABRT Configuration wiki](https://github.com/abrt/abrt/wiki/Configuration#shortened-reporting). The documentation states that Shortened Reporting has no effect in the GUI, what basically means that the GUI do not reflect on Shortened Reporting's state. So, the goal is to make the GUI aware of Shortened Reporting and not to introduce a new configuration option.

Another goal is to make ABRT's reporting work-flow as similar as possible to [Oops!'s work-flow](https://wiki.gnome.org/Design/Apps/Oops). See also https://github.com/abrt/gnome-abrt/issues/37#issuecomment-27510713. 

### GIT Branches:
*  libreport -> gh_gnome_abrt_37_ureport_comments
*  abrt -> gh_gnome_abrt_37_ureport_comments
*  gnome-abrt -> gh37_ureport_comments

### Fedora yum repository:
https://copr.fedoraproject.org/coprs/jfilak/abrt-oops/


# Shortened Reporting ON:

## Completely new problem:
1.  the GUI shows the basic information and allows user to report the problem
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-not-yet-reported.png)
2.  the reporting window requires a description
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-filled-comment.png)
    * user can check "I don't know what caused this problem" check box to suppress this requirement
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-I-dont-know.png)
3.  click on "Send" button will send an uReport to ABRT server
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-uploading.png)
    * and send the description if provided
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-sending-comment.png)
4.  the GUI shows a link to ABRT server report
    * if the description is provided "Report" button is disabled
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-report-done.png)
    * otherwise the GUI shows "Comment" button (see Auto-Reported problem)
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-reported-not-yet-commented.png)

## [Auto-Reported](https://github.com/abrt/abrt/wiki/Configuration#autoreporting) problem: 
1.  the GUI shows the basic information, a link to ABRT server and "Comment" button
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-reported-not-yet-commented.png)
2.  the comment window shows a text box for user's comment
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-fill-comment.png)
3.  click on "Send" button will send user's comment
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-sending-comment.png)
4.  the GUI shows a link to ABRT server report and the "Report" button is disabled
    ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-report-done.png)


# Shortened Reporting OFF:

The work-flow is the same as for "Shortened Reporting ON" except the reporting process continues
with backtrace analysis, private data review and creating a full bug report into Bugzilla. In contrast with
the old reporting work-flow, the comment is submitted twice. Once at ABRT server and for second time at Bugzilla in bug description.

There is also a couple of tiny differences: 
*  "Report" button is always enabled unless the problem is ```not-reportable```
   ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-full-report-done.png)
*  "Comment" button is always hidden
*  the GUI suggest reporting a problem into Bugzilla
   ![](https://jfilak.fedorapeople.org/media/shortened_reporting/gnome-abrt-ureport-sent-bugzilla-needed.png)

The full reporting steps:
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-fill-comment.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-uploading.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-ureport-sending-comment.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-upload-coredump.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-coredump-uploading.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-retrace-job-started.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-retrace-preparing.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-retrace-generating.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-private-data-edit.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-private-data-overview.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-private-data-reviewed.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-starting.png)
![](https://jfilak.fedorapeople.org/media/shortened_reporting/report-bugzilla-finished.png)


