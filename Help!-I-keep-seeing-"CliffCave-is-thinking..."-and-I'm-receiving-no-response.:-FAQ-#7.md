> **Help! I keep seeing "CliffCave is thinking..." and I'm receiving no response**

Please see an example:

![image](https://user-images.githubusercontent.com/109969937/181356628-60c9bcc4-26ab-46e4-8d64-2d04129dbea4.png)


There are many reasons why this is happening. Please read below to attempt to diagnose your issue.

1. You've put a crazy amount of numbers (e.g _99999999999999999_ or _9898989898989_) into an option (e.g The time option in the timeout command). This would cause an [Integer overload](https://en.wikipedia.org/wiki/Integer_overflow) in Java which would crash the bot. As a, countermeasure Java has added a limit that limits the number of numbers you may input. 

2. Again, you've put a crazy amount of numbers (e.g, 999999999999) into the timeout command. We are not able to control this one since Discord's API has capped us at **28** days, per option (_SECONDS, MINUTES, HOURS, and DAYS_). This is equivalent to **670** hours.

3. You don't have the correct server permissions that that command requires. For example, the _Ban_, _Timeout_, and _Kick_ all require their specific permissions which are **BAN_MEMBERS**, **KICK_MEMBERS**, **MODERATE_MEMBERS**, etc. if you believe this is an issue, please contact a _server administrator_ or the _server owner_ to request the permissions.

4. The command no longer exists (or never has)! If in the most recent update(s) a command is removed or renamed, your server would have a Ghost Slash Command (GSC) which would stay until CliffCave's removal from your server or the server deletion. One way to combat this is by going to your **Server Settings** > **Integrations** > **CliffCave** > **The GSC** > **_lock that Slash command down to an empty role or user_**. 

5. Finally, CliffCave is either **not online** or **has crashed** if you suspect this has happened, please create an issue in our [issue tracker](https://github.com/CliffCaveDiscordBot/CliffCave-Issue-TrackerPublic/issues/new/choose) and select URGENT Report.

6. CliffCave has completed the command but has not registered a response. This is nothing to worry about, but do check if the command did do something - by checking the audit log. 

Any other issues please create an issue in our [issue tracker](https://github.com/CliffCaveDiscordBot/CliffCave-Issue-TrackerPublic/issues/new/choose) and select Bug Report for CliffCave