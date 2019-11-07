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
```(index=appwhitelisting)```

Click &#39;Pivot&#39; then  &#39;Application Whitelisting&#39; to see the count increase as data is being indexed.  Most of what you need for application whitelisting reporting is now setup.