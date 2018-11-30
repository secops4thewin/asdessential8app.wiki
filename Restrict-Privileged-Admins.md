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
```
  \[WinEventLog://Security\]
  disabled = 0
  index = winevt\_security
```
**Linux**
To be added later…

Fs\_notification - To be added later

```
\[monitor:///var/log\]
index=linux\_log
disabled = 0

\[monitor:///var/adm\]
index=linux\_log
disabled = 0
```