<div id="content" align="left" style="width: 50%; margin-left: auto; margin-right:auto;">
<h1> ABRT </h1>
<h2> Description </h2>
<div id="description">
ABRT is a set of tools to help users detect and report problems. It's main purpose is to ease the process of reporting an issue and finding a solution.<br />


The solution in this context means:
<ul>
  <li>a bugzilla ticket</li>
 <li>knowledge base article</li>
 <li>updated package</li>
</ul>


 ABRT consists of a daemon that monitors logs, system crashes and triggers events based on the type of crash.
 Also provides desktop notification that popup at the time of a crash. The user can work with gnome-abrt,
 GUI that presents a list of crashes and available actions or abrt-cli, command line interface with similar functionality.
<br />
<br />
 For reporting user can select various reporting locations. Settings are available either in <b>gnome-abrt</b> under <b>Preferences</b> menu or in <b>/etc/libreport/...</b> configuration files.
<br />
<br />

 Reporting an issue consists of gathering system information about a crash, package versions, snapshot of /proc and processing that report.
 The collected data depends on the type of the problem and <b>can be customized per package/executable/library/version/etc.</b>
 Based on the configuration tool continues either by creating a microreport<sup><a href="#1">1</a></sup> and sending that microreport to an abrt server<sup><a href="#2">2</a></sup>
 (in Fedora and internal RHEL testing only) that collects anonymous statistics about crash count, top issues for packages
 and release or by sending a full report to either a customer portal, local or remote storage or bugzilla.
 User is then presented with a link to the report based on the reporting mechanism e.g: kb article or bugzilla ticket url

 <br />
 <br />
 <ul>
<li> <a id="1">1</a> <a href="https://github.com/abrt/faf/wiki/uReport#ureport1">uReport specs</a> </li>
<li><a id="2">2</a><ul><li><a href="https://abrt.brq.redhat.com/faf/summary/">https://abrt.brq.redhat.com/faf/summary/</a> (internal) <br /></li>
    <li><a href="https://retrace.fedoraproject.org/faf/summary/">https://retrace.fedoraproject.org/faf/summary/</a> (Fedora) <br /></li></ul></li>
</ul>

<h2> Features Overview </h2>
ABRT detects various kinds of problems. It watches various sources<sup><a href="#4">4</a></sup> of potential problems. For many problems it also provides a post-processing
 to analyze the problem even further and to help find possible cause and fix for the problem.

  In the current version (2.1.2) it detects:
<ul>
  <li> C/C++ crashes</li>
  <ul>
    <li>generates backtrace automatically (installs debuginfo pkgs if necessary)</li>
    <li>identifies the crashing function</li>
  </ul>
  <li> unhandled Python exceptions</li>
  <li> kernel oopses (non critical)</li>
  <li> kernel crashes (critical, system crashes)</li>
  <li> XORG crashes (xorg doesn't crash like other C/C++ programs)</li>
  <li> Java exceptions <i>(using JVMTI, still proof of concept, might have performance impact)</i></li>
</ul>
  For all these types of crashes, ABRT daemon <b>automatically collects a crash specific information</b>
  based on the configuration in /etc/libreport/events.d/ creates a report placed in /var/tmp/abrt <sup><a href="#3">3</a></sup> and <b>finds existing duplicates or reports</b>

  this report is then processed either by GUI or CLI tool
</div>
<br />
(3)
<ul>
<li> RHEL6 + F17 /var/spool/abrt</li>
<li>    F18+ /var/tmp/abrt</li>
</ul>
<h2> Usage </h2>
<h3> GUI </h3>
<div id="gui-description">
ABRT is in the default installation, so if the system is not installed using custom ks file <br />
it should be running and watching for problems in the background. <br />
When ABRT detects a problem it informs the user via the notification bubble:
</div>
<div>
<img src="http://jmoskovc.fedorapeople.org/popup-full-clipped.png" alt="G3 with the ABRT notification" width="600" height="400">
</div>
<br />
After clicking the "Report" button the the reporting wizard is started. Which will ask for an user description of what happened <br />
<div>
<img src="http://jmoskovc.fedorapeople.org/wizard-step1.png" width="600" height="400">
</div>
<br />
Then, if it's the first time, it will ask for credentials to the RH support portal:
<br />
<br />
<div>
<img src="http://jmoskovc.fedorapeople.org/wizard-asking-rht-credentials.png" width="600" height="400">
</div>

<div>
<img src="http://jmoskovc.fedorapeople.org/wizard-filling-rht-credentials.png" width="600" height="400">
</div>


<div id="problem-browser">
<h3>Problems browser</h3>
<br />
ABRT also provides a GUI application which allows users to browse detected problems. The GUI shows to users additional information about a problem such date of detection, number of occurrences, version, URL to a report and short solution text if available.
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/kerneloops.png" width="600" height="400">
</div>
<p>This figure shows a not reported kernel oops problem detect in system logs.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/ccpp-duplicate-found.png" width="600" height="400">
</div>
<p>This figure shows a reported binary crash (C/C++) problem.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/ccpp-vlc-not-reportable.png" width="600" height="400">
</div>
<p>This figure shows a crash of VLC which is not reportable to Red Hat Bugzilla.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/koops-from-vmcore.png" width="600" height="400">
</div>
<p>This figure shows a not reported kernel oops problem obtained from VMCore.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/java-not-reported.png" width="600" height="400">
</div>
<p>This figure shows an uncaught Java exception problem detected by JVM.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/python-as-root.png" width="600" height="400">
</div>
<p>This figure shows an uncaught Python exception problem detected by Python uncaught exception handler.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/ruby-not-reported.png" width="600" height="400">
</div>
<p>This figure shows an uncaught Ruby exception problem detected by Ruby uncaught exception handler.</p>
<br />
<br />
<div>
<img src="http://jfilak.fedorapeople.org/media/xorg-from-var-log-xorg0log.png" width="600" height="400">
</div>
<p>This figure shows a Xorg Server problem detect in Xorg logs.</p>
          
<div id="cli-desc">
<h3> CLI </h3>
When crash is detected on a headless server abrtd sends an email to <i>root@localhost</i> <br />
To list all crashes on a machine run: <br />

<div id="cmdline">
<br />
<b>$ abrt-cli list</b>
<br />
<br />
Which should result in a similar output:
<div>
<img src="http://jmoskovc.fedorapeople.org/abrt-cli-list.png">
</div>
Every problem has an ID which is actually a path to the saved problem data. It also has a shortcut in form @ID, so reporting a problem from cmdline is done like this: <br />
<br />
<b>$ abrt-cli report /var/tmp/abrt/something</b>
<br />
<br />
or using the shortcut:
<br />
<br />
<b>$ abrt-cli report @0</b>
<br />
<br />
</div>
<h1>libreport</h1>
It's a library which goal is to provide an unified API for reporting problem to the various bug trackers. It's purpose is to hide the differences <br />
between various bug tracking APIs and provide an abstraction so it's easy to use and the app developer doesn't have to implement support for various <br />
bug trackers separately. It also enables sharing the configuration between different applications, so user only have to set the credentials once. <br />
It's extensible via plugins and in the current version it supports reporting to: RH portal, bugzilla, email, ftp, scp, local log file. <br /><br />

<div style="font-weight: bold;">
    problem_data_t *pd = problem_data_new();<br />
    problem_data_add_text_noteditable(pd, FILENAME_COMMENT, description);<br />
    problem_data_add_text_noteditable(pd, FILENAME_REASON, summary);<br />
    problem_data_add_text_noteditable(pd, FILENAME_COMPONENT, "abrt");<br />
    char *version = xasprintf("abrt-%s", VERSION);<br />
    problem_data_add_text_noteditable(pd, FILENAME_PACKAGE, version);<br />
<br />
    /* Must be here because it computes FILENAME_DUPHASH from the content. */<br />
    problem_data_add_basics(pd);<br />
<br />
    report_problem_in_memory(pd, LIBREPORT_NOWAIT | LIBREPORT_GETPID);<br />
</div>
</div>
