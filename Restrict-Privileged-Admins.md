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