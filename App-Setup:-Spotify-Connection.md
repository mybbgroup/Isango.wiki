Site owners need to create a 'web application' at Spotify developer portal first:

`https://developer.spotify.com/dashboard/applications`

On the Create App page:
* App Name: Add a name for your new app.
* App description: Add a simple description for your app.
Now continue to "Edit settings" button where you add more:
* Website: `https://yoursite.com`
* Redirect URIs: `https://yoursite.com/member.php?action=login&gateway=spotify`and click on "Add" button.
* Bundle IDs: _Leave this field blank._
* Android Packages: _Leave this field blank._

Sample app screen should be like:

![Spotify App Screen](https://i.imgur.com/DpK3Ltx.png)
![Spotify App Screen](https://i.imgur.com/xdimoxu.png)

Now grab the provided `Client ID` and `Client Secret` (also available on this page: `https://developer.spotify.com/dashboard/applications`) and add it to your MyBB Isango plugin settings, hit "Save" button and you are done!