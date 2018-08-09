# The long story
Jetbrains changed quite a lot in their recent 2018.2 YouTrack version, so I had to reimplement the way the Worklog Viewer gets the date from YouTrack: in the earlier versions, the Worklog Viewer could download a CSV TimeTracking report and use that data.

Starting from YouTrack version 2018.2, the Worklog Viewer now performs a search for issues, to which work log events within the selected time span exist. Unfortunately Jetbrains introduced a bug, which requires the field name for the work date to be specific to the language, that has been chosen when installing YouTrack.

This issue has been resolved, but not released yet (as of August, 9th, 2018, see https://youtrack.jetbrains.com/issue/JT-47943 for details). Until the bugfix has been released, you need to define the name of the work date field, so the Worklog Viewer can use it in the query.

# The short version

If you plan on using the Worklog Viewer with a 2018.2 version of YouTrack, you need to configure the name of a field in the Settings dialog of the Worklog Viewer. This field name depends on the language, that your YouTrack was initially set up with. A list of known field names for the languages can be found further down this page.

If you don't find your language there, you need to figure that out manually by performing a search in YouTrack and guessing the proper field name. Once you get results with your query, enter the field name into your settings dialog.

Here is an example query for an englisch YouTrack instance:

`work date: {Last Month}`

If this query does not yield any results in your YouTrack instance, try replacing "work date" with anything that might better fit the selected language. Luckily the `{Last Month}` part is not language dependant and should therefore not cause any trouble (e.g. in a german YouTrack instance `Arbeitsdatum: {Last Month}` works perfectly fine.

![How to determine the field name](https://raw.githubusercontent.com/pbauerochse/youtrack-worklog-viewer/master/determining-the-field-name.gif)

Then enter the determined field into the settings dialog:

![Applying the determined field name](https://raw.githubusercontent.com/pbauerochse/youtrack-worklog-viewer/master/settings-workdate-field.png)

If you find a new field name please tell me about it by filing an issue, so I can add it to the list below. 

Thanks!

# Known field names

|YouTrack language|Work Date field name|
|-----------------|--------------------|
| English | work date |
| German | Arbeitsdatum |