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