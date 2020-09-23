NoPlugin uses Google Analytics for sending usage data to its developers. The data collected is not personally-identifiable by the developers (a random UUID is generated for each user), and it is not sold or transferred to anyone.

### Collected data

The only information collected is what types of files/embeds are detected by NoPlugin. When NoPlugin loads an old media embed, it sends the media type (e.g. Windows Media Player, QuickTime, Flash, etc.) to Google Analytics. You can see an example of this [here](https://github.com/corbindavenport/noplugin/blob/master/js/noplugin.js#:~:text=sendEvent('Media%20Load',%20'YouTube%20Flash')). The analytics also includes basic (anonymized) information about the user, including the browser, operating system, region, language, and so on.

### Opt-out

A setting for disabling all data collection is in development. See [this issue](https://github.com/corbindavenport/noplugin/issues/86) for more information.

### Permissions

Here's every permission NoPlugin needs and what it uses it for:

* **Read and change your data on all websites you visit:** NoPlugin requires access to every page you see so that it can search for all media embeds.
* **Manage your downloads**: When NoPlugin can't show plugin content inside the browser, you have the option of clicking a button for NoPlugin to download and open the video/audio file on your computer. NoPlugin needs this permission to download the file and check when it's done.
* **Display notifications**: When downloaded files are done, NoPlugin shows a notification.
* **Open downloaded files**: The notification for downloaded files includes a button to open the file.

As stated earlier, NoPlugin only uses its permissions for those exact purposes.