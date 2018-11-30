## Configure Microsoft Office Settings
When reporting against this group of controls there are various places we can get this information but the easiest place is the Windows Registry, this requires an Universal Forwarder to be deployed on each host.

**Data Required**
The data to light these dashboards for macros are:
- Windows Registry
- CMDB Data / Active Directory for additional context. (SID lookup for Registry Username)

**Windows**

The configuration detailed below is required on all Windows desktop machines that are running Office applications.  If you are using a service account to run your Universal Forwarder, the service account will need read access to the registry keys detailed below.

**Please note:** The index name that is specified below is an example and should be updated accordingly.
```
[WinRegMon://trusted\_locations]
disabled = 0
baseline = 1
hive = \\REGISTRY\\USER\\\\S\-1\-5\-21\-.+?\\Software\\Microsoft\\Office\\1[4-6].0\\(Access|Excel|Word|Outlook|PowerPoint|Publisher)\\Security\\Trusted Locations\\.\*\\.\*

proc = .\*
type = set|create|delete|rename
index = windows\_reg\_key

[WinRegMon://vba\_warnings]
disabled = 0
baseline = 1
hive = \\REGISTRY\\USER\\\\S\-1\-5\-21\-.+?\\Software\\Microsoft\\Office\\1[4-6].0\\(Access|Excel|Word|Outlook|PowerPoint|Publisher)\\Security\\.\*
proc = .\*
type = set|create|delete|rename
index = windows\_reg\_key
```
**Lookup**

Notice in the image below there is a random string S-1-5-21XXXX.  This is the SID of the user and can be used in a lookup to translate a SID to a username for reporting purposes.  Linking the SID to the username is outside the scope of this documentation but can be found here [link](http://docs.splunk.com/Documentation/Splunk/7.1.3/Knowledge/Usefieldlookupstoaddinformationtoyourevents)