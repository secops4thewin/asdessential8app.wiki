**Patching Operating Systems**

This is one of the easiest data types to start to monitor as it uses the default technology add-ons that Splunk provides.   These data types will inform the analyst when a host has been patched and if a patch is ready to deploy.

**Data Required**

- CMDB Data / Active Directory
- Windows Update Logs (Window 7 and Prior)
- Windows Update Powershell Script (Windows 10, Server 2016+)
- Linux patch logs

**Windows**

It as simple as adding the following configuration to your inputs across your hosts, the most effective way to do this in Splunk is to use a Deployment Server.   **Please note:** The index name that is specified below is an example and should be updated accordingly.

\[monitor://$WINDIR\WindowsUpdate.log\]
disabled = 0
sourcetype = WindowsUpdateLog

**Example index name replace with your correct index**

index = windowsupdate

**Linux**

Similarly to Windows, Splunk has made it easy to monitor for updates in \*nix environments.  Add the following configuration to your inputs across your hosts, the most effective way to do this in Splunk is to use a Deployment Server.   **Please note:** The index name that is specified below is an example and should be updated accordingly.

**Currently only supports Linux, OSX.**

**May require Splunk forwarder to run as root on some platforms.**

\[script://./bin/update.sh\]
disabled = 0

**Example index name replace with your correct index**

index = os
interval = 86400
source = Unix:Update
sourcetype = Unix:Update
