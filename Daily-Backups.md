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