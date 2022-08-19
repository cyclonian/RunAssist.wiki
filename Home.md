# Run Assist
## Purpose
The goal is to assist with coordinating MF runs in D2R via Discord.
•	Provide a consistent way of listing participants and zones
•	Minimize time spent outside the game for the coordinator
•	Have absolutely no hooks or interaction with D2R at all (so that we're at no risk of ban).
•	Provide a timer with warnings so that the runs can stay on track
## Build / Language
Run Assist is built using C# and the .NET Core Framework.
At this time I really have no interest in supporting other platforms.
I ask for no monetary gain for this app.  Ever.  If someone is, they're not the author.
I made this to help my own run coordination and put it out to help others.
## Author
If you wish to provide feedback
My contact is fiftytwoeighty#1333 on Discord or cyclonian on D2JSP.
Please be kind / civil.
## Repository
https://github.com/cyclonian/RunAssist
## Guide
### Overview
This application attempts to automate the common things you’ll need to do to run a series of MF runs for D2R.  There are roles for players to reserve and a timer and you need to coordinate it all.  This aims to make it a consistent experience with minimal clicks on behalf of the coordinator and all without hooking into the game itself so we do not risk a ban.
### Coordinating an MF run
Assumption: You’re coordinating your runs via Discord.
1. Start your game in D2R as normal.
2. The format for a game listing in discord is specified here: https://discord.gg/MagicFinder
RunAssist makes the text to post in discord like this:
   My MF Run-01 /// x
   Americas
   6 minute timed runs

   [GameHost - Pits]
   [MFer1 - WSK]
   [MFer2 - Chaos Sanctuary]
   [MFer3 - Cows]
   [Player - Location]
   [Player - Location]
   [Player - Location]
   [Player - Location]
3. You start the run by clicking Start in RunAssist.  This starts the timer.  This also puts text on your system clipboard.  This is the current info for the current run.  You may paste it into D2R chat if you want (Ctrl-V)
4. As the run progresses, two warning timers in RunAssist will be triggered (configurable).  At those warning times, a sound will be played to alert you in game and will put text on the system clipboard.
5. You may then paste the warning text into the game if you wish (Ctrl-V)
6. When the timer is finished, a different sound will be played.  You end the run in game and make the next as normal.

![image](https://user-images.githubusercontent.com/108347485/185678142-c418ff3f-5ac6-4370-9657-cec0ca6dd106.png)

### Player Names and Zones
Type the Player Name in the corresponding box, type the zone in the corresponding box.  Past names for both players and zones will be recalled and available via the dropdowns.  Partial matching will occur as you type.  The Clear button will clear the content in the Player Name and Player Zones boxes for the corresponding line.

The “Roles to Clipboard” button will copy the current roles to the clipboard so you can paste them into the game.  This is useful if someone new joins, e.g.:

Time remaining in run: 05:55.461 >>> [GameHost - Pits][MFer1 - WSK][MFer2 - Chaos Sanctuary][MFer3 - Cows]

![image](https://user-images.githubusercontent.com/108347485/185678366-1ffc4434-b703-427e-9744-6313dd01138c.png)

### Game configuration / setup
**Game Name: **The name of the game you’re making in D2R.  The Game Run # will be appended onto this for the discord message.

**Password: **The password for users to provide in D2R

**Region: **This is the region you’re running your game on (Americas, Europe or Asia)

**Run Time: **This is how long each run will be.  Expecting a time format, e.g.: 6:00 for 6 minutes, or 5:30 for 5 minutes, 30 seconds.

**Warn1 Time: **When the first warning action should take place.  A sound will be played and text will be placed on the clipboard

**Warn1 Msg: **The text content that will be put on the clipboard.  If you provide a “{0}” in the text, it will place the warning time there.

**Warn2 Time: **When the second warning action should take place.  A sound will be played and text will be placed on the clipboard

**Advert: **This is a message you can copy to the clipboard via a hotkey so you can drive participants to your Discord or other coordinating medium.

**Note: **This is the text content that will display beneath the Region in the discord text.  You can put any note you want here for your run.  {0} will be replaced with the Run Time’s minute value for your runs.

![image](https://user-images.githubusercontent.com/108347485/185678436-e97ea543-5150-4f1b-a2f6-ac3812462c60.png)

### The Timer
**Start: **Starts the timer.  Copies the current player names, their zones and the current game time to the system clipboard

**Stop: **Pauses the current timer

**Reset: **Resets the timer back to the Run Time value

**Next Game: **Click at the end of a run.  This will increment the current game number and then put the discord game run description text on the system clipboard (so you can edit your post)

**Auto Timer on NG: **When this is checked, the timer will automatically start after X seconds provided in the delay field

![image](https://user-images.githubusercontent.com/108347485/185678658-f73114c3-7b57-4a66-88ea-8ab5c313eaf2.png)

### Misc buttons / settings

**Overlay Settings: **Opens settings for the overlay.  Size, position and change colors for the overlay here.

**Edit Key Bindings: **RunAssist provides 5 key bindings that can be used while in-game.  These toggle the timer, go to next game, copies the current roster and roles with run time, toggles the overlay on or off and finally copies the Advert to the clipboard.

**Options: **Some more seldom modified options.  Timezone is the timezone that will be shown in the timstamps produced for the discord messages. Num Padding is how many digits the Game Name’s run # will have.  E.g. a value of 2 will display Run # 7 as “07”.  Region provides the Region for your game runs as well as whether to include in it in the game info text.

**Current to Clipboard: **If you ever need to manually copy the current run information for discord to make an edit for your post.  E.g. if a new player joins mid-run.

**Save to File: **This is there to manually save the current content to file so it will be auto-loaded the next time you start RunAssist.

**About...: **Displays a brief description of RunAssist

![image](https://user-images.githubusercontent.com/108347485/185679040-facf8cd0-cec7-41c7-8b3f-ebe28c3a2d9e.png)