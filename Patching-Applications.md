## Patching Applications

When reporting against patched applications we are utilising installation information to get an understanding of what hosts have been patched, what version and most importantly when.

**Data Required**

The data to light these dashboards for Patching Applications are:

- Windows Application Event Logs
- Event Code 1022, 1033, 1036
- CMDB Data / Active Directory for additional context

**Windows**

It as simple as adding the following configuration to your inputs across your hosts, the most effective way to do this in Splunk is to use a deployment server.   **Please note:** The index name that is specified below is an example and should be updated accordingly.

\[WinEventLog://Application\]
disabled = 0
index = winevt\_application

**Linux**
Work in progress.  Have a suggestion.  Email canberra[@]splunk[.]com