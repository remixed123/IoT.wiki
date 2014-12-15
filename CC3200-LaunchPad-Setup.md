# **Prerequisites**
* CC3200 LaunchPad - https://store.ti.com/cc3200-launchxl.aspx
* Code Composure Studio - http://processors.wiki.ti.com/index.php/Download_CCS
* Visual Studio 2013 Community Edition - http://www.visualstudio.com/en-us/news/vs2013-community-vs.aspx
* UniFlash for CC3100/CC3200 -http://processors.wiki.ti.com/index.php/CCS_UniFlash_-_CC3100/CC3200_Edition
* CC3200 SDK and Firmware Update - http://www.ti.com/tool/cc3200sdk

# **Setup Steps**

### Generate Shared Access Token

1. Use the code provided in the Repository [here](https://github.com/remixed123/IoT/blob/master/CC3200/SAS_Token_Creation_Code.txt), to generate a Shared Access Token.

### Edit main.c to reflect your Azure setup and Shared Access Token details

1. Change #define EH_SERVER_NAME to #define <Your_EH_Server_Name>
1.  Change #define POSTHEADER "POST /swiftsoftware-eh/messages HTTP/1.1\r\n" to #define POSTHEADER "POST /<Your_EH_Server_Name>/messages HTTP/1.1\r\n"
1. Change #define HOSTHEADER "Host: swiftsoftware-ns.servicebus.windows.net\r\n" to #define HOSTHEADER "Host: <You_Service_Bus_Name_Space.servicebus.windows.net\r\n"
#define AUTHHEADER "Authorization: SharedAccessSignature sr=swiftsoftware-ns.servicebus.windows.net&sig=6sIkgCiaNbK9R0XEpsKJcQ2Clv8MUMVdQfEVQP09WkM%3d&se=1733661915&skn=EventHubPublisher\r\n" to #define AUTHHEADER "Authorization: SharedAccessSignature sr=<Your_Service_Bus_Name_Space>.servicebus.windows.net&sig=<Your_Shared_Access_Token>&se=1733661915&skn=<Your_Eventhub_Shared_Access_Policy>\r\n"

### Save the Certificate Authority on the CC3200 Flash

1. * Use the certificate authority file "azurecacert.cer" which is located [here](https://github.com/remixed123/IoT/tree/master/CC3200).
1. Start UniFlash for the CC3200/CC3100
1. In Uniflash, click the "add file" option.
1. Name the file to /cert/azurecacert.der
1. In the Url field browser to the location of were you have stored azurecacert.cer 
1. Select the Erase and Update check boxes
1. Select the top of the tree (CC31x Flash Setup Control) and then press program.

**Additional Assistance:** [UniFlash Quicl Start Guide](http://processors.wiki.ti.com/index.php/CC31xx_%26_CC32xx_UniFlash_Quick_Start_Guide).

**Note:** You can download your own Certificate from a browser or from the Certificate Manager in Windows. Azure uses the Baltimore CyberTrust Root. Details on how to perform these steps can be found [here](http://processors.wiki.ti.com/index.php/CC32xx_SSL_Demo_Application#CA_Certificate), at the bottom of the page.