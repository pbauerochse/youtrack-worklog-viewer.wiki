# YouTrack Worklog Viewer Settings

The following settings are required:

|Option|Description|
|------|-----------|
|**YouTrack URL**|This is where your YouTrack instance is installed. Example: If you can access your YouTrack dashboard via `https://issues.mycompany.com/dashboard` then you need to enter `https://issues.mycompany.com` into this field|
|**YouTrack Version**|YouTrack has changed quite a few bits in version 2017.4. This settings determines, whether the Worklog Viewer uses the older version, or the newest version of the endpoints. This setting also affects the available authentication methods|
|**YouTrack Authentication Method**|This setting determines, how the YouTrack Worklog Viewer authenticates on your behalf with YouTrack. This is required to retrieve the data from YouTrack. Please see the sections below on details about the authentication methods|
|**Username**|Your YouTrack username. This field might be used in the authentication methods, and is required to distinguish your own worklogs from those of your coworkers. Make sure this value is set to the **exact** value, that you can see in your YouTrack user profile under "Login"|

Depending on which YouTrack version and Authentication method you choose, additional required fields will appear

## Authenticating with your YouTrack instance

For the Worklog Viewer to retrieve the worklogs, it needs to authenticate against the YouTrack services on your behalf. Prior to YouTrack Version 2017.4, you have the choice of all three supported authentication methods. Starting from 2017.4, only Permanent Token authentication is supported.

|Method|YT 2017.3 or older|YT 2017.4 or newer|Description|
|------|--------------------|--------------------|-----------|
|API Login / Cookie|yes|no|Requires your username and password to authenticate. After authenticating once, only the returned cookie is used to authenticate in further requests|
|OAuth2|yes|not tested|Requires your username and password, as well as a service secret and service id to authenticate. Also requires you, to perform additional configuration in your YouTrack instance|
|Permanent Token|in newer versions|yes|Requires you to generate a token in YouTrack, which then will be used to authenticate. No other credentials are required to authenticate|

### Permanent Token
This is the preferred method of authentication and starting from YouTrack 2017.4, the only supported authentication method. The username is not required for authentication purposes, but is used to distinguish your own worklogs (for the own tab) from those of your colleagues.

How to generate a permanent token is explained [on this Jetbrains page](https://www.jetbrains.com/help/youtrack/standalone/Manage-Permanent-Token.html). Use "YouTrack" as scope. Please note, that you need to have the YouTrack "Service View" role, to generate these tokens. The token will be displayed to you only once. If you forget that token, you have to generate a new one, so copy it instantly into the appropriate YouTrack Worklog Viewer field.

### API Login / Cookie based auth (not supported in YouTrack versions newer than 2017.3)

Provide your username and password to authenticate with YouTrack. 

### OAuth2

Jetbrains is planning to turn off the REST API way of authenticating and replace it with a more secure method: OAuth2. To get OAuth2 running you need to do a fair amount of extra work but this effort results in better security.

Please note, that this authentication method is not supported in future YouTrack Worklog Viewer versions, as it should be replaced with permanent token authentication.

To get OAuth2 authentication working you need to set up a Service in the YouTrack Hub for the YouTrack Worklog Viewer. This only needs to be done once by your YouTrack administrator. The following steps will guide you as an administrator through the process.
 
#### Step 1 - Setup the Service
Login to the YouTrack Hub. This is the service which get's installed in the background when you set up your YouTrack instance. 

If you (or your administrator) downloaded and installed YouTrack yourself, then the Hub can usually be found by pointing your browser to `<YourYouTrackBaseUrl>/hub` (e.g. if your YouTrack dashboard can be accessed with `https://issues.mycompany.com/dashboard` then your Hub URL most likely is `https://issues.mycompany.com/hub`).

If you signed up for a JetBrains hosted YouTrack plan, your Hub URL might be a little different: If you can access your dashboard via `http://mycompany.myjetbrains.com/youtrack/dashboard` then your Hub URL is most likely something along `http://mycompany.myjetbrains.com/hub`.

Once you opened the Hub web-interface click on "More settings" and then "Services" in the top navigation.

![Step 1 - Create Service in Hub](https://raw.githubusercontent.com/pbauerochse/youtrack-worklog-viewer/master/oauth_step1_service.png)

Then click on "Create Service..." and put in a name for the service (e.g. YouTrack Worklog Viewer). You may leave the Home URL blank or put in the link to the github page. Then click on "Create Service"

#### Step 2 - Set the service to trustworthy
Once you created the service, you need to set this service to trusted by clicking the "Trust" button. 

![Step 2 - Trust and Client ID](https://raw.githubusercontent.com/pbauerochse/youtrack-worklog-viewer/master/oauth_step2_trust_and_client_id.png)

The generated ID later needs to be copied to every YouTrack Worklog Viewer client that accesses the data from this YouTrack instance.

#### Step 3 - Set or generate the service secret
Now you need to obtain the secret token. YouTrack can generate a token for you or you may set a fixed token. This token and the client id from step 2 need to be copied to your YouTrack Worklog Viewer settings in step 4.
 
![Step 3 - The service secret](https://raw.githubusercontent.com/pbauerochse/youtrack-worklog-viewer/master/oauth_step3_secret_token.png)

Attention: The token presented to you in that popup window is **NOT** the currently set token. It is a newly generated random token that gets set once you click on "Change Secret". Make sure you copy the token *before* changing it or you will never ever see that token again and have to generate a new one.

#### Step 4 - Set the client Id and secret token in YouTrack Worklog Viewer
Now that you have obtained the client id and the secret token, you need to paste that information into your YouTrack Worklog Viewer settings dialogue

![Step 4 - YouTrack Worklog Viewer settings](https://raw.githubusercontent.com/pbauerochse/youtrack-worklog-viewer/master/oauth_step4_ywlv_settings.png)

Set the authentication method to OAuth2 and click on "Save". Now you should be good to go with OAuth2. 

The OAuth2 secret token will be encrypted in the same way the user password gets encrypted, before saving it to the `youtrack-worklog.properties` file.

#### Optional Step 5 - Service for every single user
To add even more security you could consider repeating all steps for every single user that uses the YouTrack Worklog Viewer, so they won't share a single service id and service secret.
This is an optional step and is not required. The OAuth2 authentication works perfectly fine with a shared service id and secret.
