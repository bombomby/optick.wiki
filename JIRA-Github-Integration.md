Optick provides integration with popular task tracking systems: JIRA and Github.
Integration with task tracking systems is extremely useful feature which allows to generate a task straight from Optick GUI and automatically attach all the data to the task: capture, screenshot, etc.

[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl.png]]

To open Task Tracker integration control - click on the "Report Issue" button:
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_ReportIssue.png]]

Click on the "Add new Task Tracker" button to add a new target:
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_AddGithub.png]]

# Github
To add a new Github Tracker - select GitHub item from the dropdown menu and specify {USER_NAME} and {PROJECT_NAME}.
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_AddGithubProject.png]]

# JIRA
To add a new JIRA Tracker - select JIRA item from the dropdown menu and specify target URL for your JIRA server.<br/>
Replace {PROJECT_ID} with your project ID:<br/>
https://confluence.atlassian.com/jirakb/how-to-get-project-id-from-the-jira-user-interface-827341414.html.<br/>
If you don't have administrator acces - you could extract project ID from the source code of the "Create Issue" web-page:<br/>https://community.atlassian.com/t5/Jira-questions/JIRA-Project-ID/qaq-p/193094.
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_AddJIRA.png]]

JIRA usually has a quite small file limit for the attachments. To solve this problem Optick could upload captures to the shared network drive, so we could add a link to the capture and reference screenshot image directly from the body of the task.

Prepare a shared network folder where Optick could upload captures (e.g. "\\SERVER-NAME\SharedFolder\Optick\").
Start a very simple IIS web-server to host files from the shared network folder over http (google IIS web server).

Add a new local network storage for Optick - click on the "Add New Storage" button:
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_AddStorage.png]]

Put path to the shared network folder into "Uload URL" field. Put address of the local web-server which serves files from the shared network folder.<br/>
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_AddStorageURL.png]]

That's it. Settings are automatically saved to the "Config.xml" next to the executable. This config file could be shared with other people from the company - e.g. submit it alongside with Optick.exe to the version control system.

Once all the setup is done - you could create a new bug in just one click!
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/SourceControl_JIRAWebPage.png]]


