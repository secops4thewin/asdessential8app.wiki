# Essential 8 Setup Guide












 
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