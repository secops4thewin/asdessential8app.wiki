## User Application Hardening
This collection of controls looks to see if your organisation configures their web browsers to block Flash (ideally uninstall it), advertisements and Java on the Internet. Also, disabling unneeded features in Microsoft Office (e.g. OLE), web browsers and PDF viewers.

**Data Required**
The data to light these dashboards for user application hardening are:

- Proxy data
- CMDB Data / Active Directory for additional context

**Important Fields**
The important fields that must be logged in your proxy prior to matching to the Web data model are:

- Action - allowed or blocked
- URL category
- Destination domain / URL
- User Agent

**How to Collect**
Web proxy systems normally send data via syslog.  Splunk recommends a dedicated syslog server that has a Universal Forwarder installed on it sending data to Splunk indexers