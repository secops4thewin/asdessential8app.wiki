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
