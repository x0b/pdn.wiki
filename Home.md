#Info
**pyLoad Desktop Notification** (PDN) is a Greasemonkey script for pyLoad web interface. It notifies you when pyLoad has to solve a captcha. 

You can continue using over tabs or even other applications. A click on the notification brings you directly to the captcha dialog.

NOTE: This script depends on the Notification API after Firefox 22. Earlier versions probably won't work.

## Installation
0. Install pyLoad and activate the Webinterface.
1. If you don't have it already, [install Greasemonkey](https://addons.mozilla.org/firefox/downloads/latest/748/addon-748-latest.xpi) (Firefox).
2. Install [the PDN script](https://raw.githubusercontent.com/x0b/pdn/master/pdn.user.js).
3. If pyLoad is running on a different ip than localhost or a port which is not 8000, you need to add this URL:

**Firefox:** Open the **≡**-menu, select "Addons". In the category "Userscripts" search for "pyLoad Desktop Notifications" and open "Settings". Click on "Add" and enter the URL for your pyLoad frontend, for example:
- `http://192.168.1.17/*`
- `https://your-secret-dyndns-name.com/*`

## Issues 
At the moment, there are some bugs, or to be more precise "_cases in which the notfication behavior is not what a normal human would probably expect it to be_", including:
* **receiving multiple notifications for one captcha, not receiving multiple notifications for multiple captchas**
<br/>This is an issue which is caused by pyLoad itself. pyLoad does not tell how much captchas there are or which captcha should be solved. We might find a workaround for some of these issues.
* **receiving notifications even when the webinterface is present**
<br/>Should be fixed in an upcoming release.
* **when clicking on a notification, there is no captcha**
<br/>This happens when the captcha times out between creating the notification and sending a solution. Since pyLoad doesn't tell us which captcha should be solved, we can't work around by removing the notification before timeout.
