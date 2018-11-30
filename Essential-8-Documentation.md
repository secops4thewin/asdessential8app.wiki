# Essential 8 Setup Guide
## Overview
This guide does not cover the step by step details for deploying forwarders and getting data in but allows you to see the flow and process of getting each dashboard to light up.

**What is the Essential 8**
[link](https://acsc.gov.au/publications/protect/essential-eight-explained.htm)

**Process**
To deploy the Essential 8 Add-On for Splunk and Essential 8 App For Splunk there are some steps that need to be followed.  We will cover most but not all components.

**App / Add-On Dependencies**
1. Essential 8 Add-On For Splunk [link](https://splunkbase.splunk.com/app/4049/)
2. Essential 8 App For Splunk - [link](https://splunkbase.splunk.com/app/4050/)
3. Splunk Common Information Model - [link](https://splunkbase.splunk.com/app/1621/)

**Single Instance**
All add-ons are supported in a single-instance Splunk Enterprise deployment.

**Follow these steps to install each app in a single-instance deployment.**

1. **Download the add-on and apps from** [Splunkbase](http://splunkbase.splunk.com/).
2. From the Splunk Web home screen, click the gear icon next to **Apps**.
3. Click **Install app from file**.
4. Locate the downloaded file and click **Upload**.
5. If Splunk Enterprise prompts you to restart, do so.
6. Verify that the add-on appears in the list of apps and add-ons. You can also find it on the server at $SPLUNK\_HOME/etc/apps/\&lt;Name\_of\_add-on\&gt;.

**Distributed Instance**


For an overview on how to install an add-on or app in a distributed environment please see the following link.  
[link](https://docs.splunk.com/Documentation/AddOns/released/Overview/Distributedinstall)

**Where to install these add-ons**

| **App Name** | **Indexer** | **Search Head** | **Heavy Forwarder** | **Universal Forwarder** |
| --- | --- | --- | --- | --- |
| Essential 8 Add-On For Splunk | X | X | X |   |
| Essential 8 App For Splunk |   | X |   |   |
| Splunk Common Information Model |   | X |   |   |

Note: Heavy forwarder required if used as an interim forwarder.

## Application Whitelisting

For this example we are going to use Microsoft AppLocker [link](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/applocker/applocker-overview) data.  AppLocker is a Microsoft product that is part of the Windows Operating System that helps you control which apps and files users can run. These include executable files, scripts, Windows Installer files, Dynamic-Link Libraries (DLLs), packaged apps, and packaged app installers.

**Data Required**
The data to light these dashboards for Application Whitelisting are:
- XML Formatted Windows Event Log
- CMDB Data / Active Directory.

For getting CMDB data in follow the Splunk blog below for an easy search to output your identities and assets to a lookup table.  For the app to function we will not use the asset and identity mode

[link](http://docs.splunk.com/Documentation/ES/5.1.0/Admin/Examplemethodsofaddingassetandidentitydata#Collect_asset_and_identity_data_from_Active_Directory)

For XML Windows Event Log data for Applocker utilise the following app on GitHub that is located here [link](https://github.com/secops4thewin/TA-Applocker)

This app needs to be deployed to the following locations:

**Single Instance**
1. Download the add-on from github to $SPLUNK\_HOME/etc/apps/TA-Applocker
2. Restart Splunk Enterprise

**Distributed Deployment**


| **App Name** | **Indexer** | **Search Head** | **Heavy Forwarder** | **Universal Forwarder** |
| --- | --- | --- | --- | --- |
| TA-Applocker | X | X | X | X |

**Deploy to Universal Forwarder - Deployment Server**

Follow the steps in the following link to deploy the applocker app to the universal forwarders.

[link](https://docs.splunk.com/Documentation/Splunk/7.2.0/Updating/Updateconfigurations)

**Data Requirements**

When collecting application whitelisting data it is important to collect allows, blocks and audit events.  Why is block not enough?

- Does not show bypasses of your application whitelist such as:
  - Malicious insider moving files to a location where they can run them
  - Malicious external moving files to a location where they can run them
  - An accidental insider, who moves files to get their work done
- Makes it harder to detect whether application whitelisting is in enforcement mode

 **Macro**

- On your Search Head
- Click Settings
- Under knowledge click &#39;Advanced Search&#39;
- Click &#39;Search macros&#39;
- Change the app selection to &#39;Essential 8 Add-On for Splunk&#39;
- Select the appwhitelisting\_index stanza
- Replace the double quotes for the index name that stores the Application Whitelisting data like below

Click &#39;Pivot&#39; then  &#39;Application Whitelisting&#39; to see the count increase as data is being indexed.  Most of what you need for application whitelisting reporting is now setup.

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

## Restrict Privilege Administrators

This is one of the most varied data reporting requirements and is a continuous job to keep on top of. To be successful requires not only knowledge of your environment but more importantly an internal definition of what your organisation deems as a privileged administrator.  You can always use the definition from the Information Security Manual (ISM).

**ISM Definition**

_Privileged access is considered to be access which can give a user one or more of:_

- _the ability to change key system configurations_
- _the ability to change control parameters_
- _access to audit and security monitoring information_
- _the ability to circumvent security measures_
- _access to data, files and accounts used by other users, including backups and media_
- _special access for troubleshooting a system_

My addition to the ISM definition I have the following definition

A privileged identity is any identity who has the capability and permissions to perform the following actions:_

- _Modify another identities capability, access or permissions_
- _Create or delete an identity_
- _Create / modify / update  / delete any asset_

In two paragraphs I may have just created a war on the definition of a privileged administrator :-).  You do not need to agree with me, but you do need a definition as you can see it will have an impact on what you measure and report. Now for the data required.

**Data Required**

The data to light these dashboards for Restricting Privileged Administrators is going to be varied.  However, we use two important CIM data models

Authentication Privileged - [link](https://docs.splunk.com/Documentation/CIM/4.11.0/User/Authentication)

## Change Analysis

[link](https://docs.splunk.com/Documentation/CIM/4.11.0/User/ChangeAnalysis)

A lot of the Technology Add-Ons (TA&#39;s) have this mapping done for you so you can get a lot of the way with default TAs.

What happens if you have a custom solution that does not have a TA.  Let me walk you through how I would approach this.

You have seen my definition above, now I need to do two things identify what technologies I have in my environment and what data needs to be logged.  In my example environment I have the following:

- Network infrastructure
  - Proxies
  - Routers
  - Firewalls
  - VPNs
  - Switches etc.
- Windows Servers
- Linux Servers
- Multi-factor Authentication
- Active Directory
- Exchange
- Microsoft SQL
- AWS Infrastructure



Now I use the definition that ISM provides and my own definition and ask the same question across each of the technologies.  For example if I have a proxy server how can I detect users who against the proxy technology:

- Can make system configuration changes
- Control parameter changes
- Access to audit and security monitoring information in the proxy
- Ability to circumvent security measures (new proxy rules)
- Access to data, files and accounts used by other users, including backups and media
- Special access for troubleshooting the proxy

- Modify another identities capability, access or permission to this proxy
- Create or delete an identity in the proxy
- Create / modify / update  / delete any asset inside of the proxy

Now I have asked these questions I can actively check to see when I make changes that are detailed above if the data arrives in Splunk.  I then need to map each of the hosts to either the privileged authentication data model or the change analysis data model.  To learn how to map data to the CIM visit the following URL.

[link](https://docs.splunk.com/Documentation/CIM/4.11.0/User/UsetheCIMtonormalizedataatsearchtime)

However the high level example is below.

Now repeat this same question for each of your technologies :).  Don&#39;t stress at the size of the task.  You may find that the majority of your work is done for you.

**Windows**

It as simple as adding the following configuration to your inputs across your hosts, the most effective way to do this in Splunk is to use a deployment server.   **Please note:** The index name that is specified below is an example and should be updated accordingly.

\[WinEventLog://Security\]
disabled = 0
index = winevt\_security

**Linux**
To be added later…



Fs\_notification - find

\[monitor:///var/log\]
index=linux\_log
disabled = 0

\[monitor:///var/adm\]
index=linux\_log
disabled = 0

## Configure Microsoft Office Settings
When reporting against this group of controls there are various places we can get this information but the easiest place is the Windows Registry, this requires an Universal Forwarder to be deployed on each host.

**Data Required**
The data to light these dashboards for macros are:
- Windows Registry
- CMDB Data / Active Directory for additional context. (SID lookup for Registry Username)

**Windows**

The configuration detailed below is required on all Windows desktop machines that are running Office applications.  If you are using a service account to run your Universal Forwarder, the service account will need read access to the registry keys detailed below.

**Please note:** The index name that is specified below is an example and should be updated accordingly.

\[WinRegMon://trusted\_locations\]
disabled = 0
baseline = 1
hive = \\REGISTRY\\USER\\\\S\-1\-5\-21\-.+?\\Software\\Microsoft\\Office\\1[4-6].0\\(Access|Excel|Word|Outlook|PowerPoint|Publisher)\\Security\\Trusted Locations\\.\*\\.\*

proc = .\*
type = set|create|delete|rename
index = windows\_reg\_key

\[WinRegMon://vba\_warnings\]
disabled = 0
baseline = 1
hive = \\REGISTRY\\USER\\\\S\-1\-5\-21\-.+?\\Software\\Microsoft\\Office\\1[4-6].0\\(Access|Excel|Word|Outlook|PowerPoint|Publisher)\\Security\\.\*
proc = .\*
type = set|create|delete|rename
index = windows\_reg\_key

**Lookup**

Notice in the image below there is a random string S-1-5-21XXXX.  This is the SID of the user and can be used in a lookup to translate a SID to a username for reporting purposes.  Linking the SID to the username is outside the scope of this documentation but can be found here [link](http://docs.splunk.com/Documentation/Splunk/7.1.3/Knowledge/Usefieldlookupstoaddinformationtoyourevents)

 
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

## Multi-factor Authentication**
Multi-factor authentication needs to be reported on all systems including for VPNs, RDP, SSH and other remote access solutions, and for all users when they perform a privileged action or access an important (sensitive/high-availability) data repository.

**Data Required**
The data to light these dashboards for Multi-factor authentication are:

- Multi-factor authentication activity data
- CMDB Data / Active Directory for additional context

**Tag creation**
- On your Search Head
- Click Settings
- Click tags
- Click &#39;list by tag name&#39;
- Create a tag that has &#39;multifactor&#39;.  My example uses okta as the data source as shown below

 
**Fields for Multi-factor Authentication Data Model**
This is a custom data model that has been built for reporting against Multi-factor authentication. Let&#39;s take a look at the fields and a description of each that need to be mapped.

| **Field** | **Description** | **Examples** |
| --- | --- | --- |
| action | Whether the action was successful or not. I.e The pin for a MFA attempt was good or not | success, failure |
| app | The application that is requesting MFA. | &#39;winrdp&#39;, &#39;ssh&#39;, &#39;myremoteaccess.gov.au&#39; |
| dest | The target involved in the authentication. You can alias this from more specific fields, such as dest\_host, dest\_ip, or dest\_nt\_host. | jumphostrdp,10.4.5.33, jumphostrdp.mydomain.local |
| dvc | The device that reported the MFA event | mfasrv001, 10.22.11.42 |
| message | The message in the log | Failed Google Authenticator factor attempt, Successful MFA Verify Push factor attempt, Successful SMS Authentication factor attempt |
| src | The source of the MFA event (Where the user has triggered the request from).  Can be hostname, source ip address | 10.25.66.22, wks001 |
| src\_ip | The IP address of the source | 10.25.66.22 |
| tag | This automatically generated field is used to access tags from within data models. Do not define extractions for this field when writing add-ons. | multifactor |
| user | The name of the user involved in the event, or who initiated the event. | jbloggs, admin\_ssmith |
| vendor | The vendor of the MFA system | RSA |
| vendor\_product | The vendor product name of the MFA system | SecurID |

## Daily Backups 

Some of the key metrics that this group of controls is looking at is daily backups of important new/changed data, software and configuration settings. Also to show test restoration activities

**Data Required**

The data to light these dashboards for Multi-factor authentication are:

- Backup activity data
- CMDB Data / Active Directory for additional context

**Tag Requirements**

| **Dataset name** | **Tag name** |
| --- | --- |
| Backup | backup |
| |\_\_\_\_ Host\_Backup | host\_backup |
| |\_\_\_\_ File\_Backup | file\_backup |
| |\_\_\_\_ Configuration\_Backup | configuration\_backup |
| Restore | restore |
| |\_\_\_\_ Host\_Restore | host\_restore |
| |\_\_\_\_ File\_Restore | file\_restore |
| |\_\_\_\_ Configuration\_Restore | configuration\_restore |

**Fields for Daily Backup Data Model - Backup**

This is a custom data model that has been built for reporting against backup activity. Let&#39;s take a look at the fields and a description of each that need to be mapped.

| **Field** | **Description** | **Examples** |
| --- | --- | --- |
| action | Whether the action was successful or not. I.e The backup was successful or not | success, failure |
| backup\_type | The type of backup.  Full, incremental | full, incremental |
| dvc | The device that was involved in the backup. Can be a server name, network device etc | filesrv001, sw001, fwsm02 |
| file\_name | The file name that was backed up (Optional for host backup) | jumphostrdp,10.4.5.33, jumphostrdp.mydomain.local |
| message | The message in the log | &quot;The backup operation has finished successfully.&quot;, &quot;The backup operation has failed&quot;. |
| src | The source of the MFA event (Where the user has triggered the request from).  Can be hostname, source ip address | 10.25.66.22, wks001 |
| product | The vendor product name of the MFA system | SecurID |
| tag | This automatically generated field is used to access tags from within data models. Do not define extractions for this field when writing add-ons. | multifactor |
| user | The name of the user involved in the event, or who initiated the event. | jbloggs, admin\_ssmith |
| vendor | The vendor of the MFA system | RSA |
| product | The vendor product name of the MFA system | SecurID |