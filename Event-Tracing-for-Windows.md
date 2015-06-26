## Brofiler uses full power of Event Tracing for Windows.
This API provides access to the huge amount of low-level events.

Using this API Brofiler collects precise information about all Context Switches that occur during profiling session.<br />This information is super useful and show all the stalls and interceptions.

To get ETW on wheels one should launch the game 'As Administrator'.<br />
It's the only way to get this events from Windows.

There are several possible errors during ETW initialization:<br /><br />
**1. ETW can't start: launch your game As Administrator to get precise information about context switches**<br />
_Do what it says. The only way to collect this handy events is to launch your game with administrator rights._<br /><br />
**2. ETW session already started (Reboot should help)**<br />
_This means, that ETW session is already started. There are several reasons, the most common is incorrect shutdown        of the previous session. Although it's very rare error, reboot should definitely help in this situation._