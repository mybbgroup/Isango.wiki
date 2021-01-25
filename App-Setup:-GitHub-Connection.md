Site owners need to create a 'web application' at GitHub developer portal first:

`https://github.com/settings/developers` then continue to "oAuth Apps"

On the Create App page:
* Application name: Add a name for your new app.
* Homepage URL: `https://yoursite.com`
* Application description (optional): Add a simple description for your app.
* Authorization callback URL: `https://www.mybb.group/member.php?action=login&gateway=github`
* In the next step you can upload your logo image (optional).

Sample app screen should be like:

![GitHub App Screen](https://i.imgur.com/x3TZM7L.png)

Now grab the provided `Client ID` and `Client Secret` (also available on this page: `https://github.com/settings/developers`) and add it to your MyBB Isango plugin settings, hit "Save" button and you are done!

**Note: GitHub requires for login/registration public email address. Please do not forget to change it in your profile settings and also add the email in your profile page on the left side under your avatar image!**