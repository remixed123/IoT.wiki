# **Prerequisites**
* CC3200 LaunchPad - https://store.ti.com/cc3200-launchxl.aspx
* Code Composure Studio - http://processors.wiki.ti.com/index.php/Download_CCS
* Visual Studio 2013 Community Edition - http://www.visualstudio.com/en-us/news/vs2013-community-vs.aspx
* UniFlash for CC3100/CC3200 -http://processors.wiki.ti.com/index.php/CCS_UniFlash_-_CC3100/CC3200_Edition
* CC3200 SDK and Firmware Update - http://www.ti.com/tool/cc3200sdk

# **Setup Steps**

## Generate Shared Access Token

* Use the code provided in the Repository [here](https://github.com/remixed123/IoT/blob/master/CC3200/SAS_Token_Creation_Code.txt), to generate a Shared Access Token.

## Edit main.c to reflect your Azure setup and Shared Access Token details

* Change #define EH_SERVER_NAME to #define <Your_EH_Server_Name>
* Change #define POSTHEADER "POST /swiftsoftware-eh/messages HTTP/1.1\r\n" to #define POSTHEADER "POST /<Your_EH_Server_Name>/messages HTTP/1.1\r\n"

## Save the Certificate Authority on the CC3200 Flash

* Start UniFlash
* 