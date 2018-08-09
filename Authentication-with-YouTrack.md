# YouTrack Worklog Viewer Settings

The following settings are required:

|Option|Description|
|------|-----------|
|**YouTrack URL**|This is where your YouTrack instance is installed. Example: If you can access your YouTrack dashboard via `https://issues.mycompany.com/dashboard` then you need to enter `https://issues.mycompany.com` into this field|
|**YouTrack Version**|YouTrack has changed quite a few bits in version 2017.4. This settings determines, whether the Worklog Viewer uses the older version, or the newest version of the endpoints. This setting also affects the available authentication methods|
|**Username**|Your YouTrack username. This field might be used in the authentication methods, and is required to distinguish your own worklogs from those of your coworkers. Make sure this value is set to the **exact** value, that you can see in your YouTrack user profile under "Login"|
|**Permanent Token**|This token will be used to authenticate with YouTrack. You need to set it up in your YouTrack instance and copy the value to the settings dialog|

Depending on which YouTrack version additional required fields might appear.

## Authenticating with your YouTrack instance

For the Worklog Viewer to retrieve the worklogs, it needs to authenticate against the YouTrack services on your behalf. Starting from YouTrack version 2017.4, only Permanent Token authentication is allowed.

### Permanent Token
This is the only supported method of authentication starting from YouTrack 2017.4. The username is not required for authentication purposes, but is used to distinguish your own worklogs (for the own tab) from those of your colleagues.

How to generate a permanent token is explained [on this Jetbrains page](https://www.jetbrains.com/help/youtrack/standalone/Manage-Permanent-Token.html). Use "YouTrack" as scope. Please note, that you need to have the YouTrack "Service View" role, to generate these tokens. The token will be displayed to you only once. If you forget that token, you have to generate a new one, so copy it instantly into the appropriate YouTrack Worklog Viewer field.