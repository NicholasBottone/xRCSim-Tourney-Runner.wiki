# How to run an event

#### Setting up for the competition

1. Ensure that you have the latest version of [Java](https://www.java.com/) and [Python3](https://www.python.org/downloads/) installed.  Afterwards, open a command line and run the following commands (each line separately):
```
python3 -m pip install --upgrade pip
pip3 install gspread
pip3 install pandas
pip3 install gspread_dataframe
pip3 install oauth2client
```

2. Generate a qualification match schedule.  I recommend using [MatchMaker by Idle Loop](https://idleloop.com/matchmaker/download.php) or [Cheesy Arena by Team 254](https://github.com/Team254/cheesy-arena).  Save the raw schedule file as "schedule.csv" in the same directory as the JAR.
    - See [this file](https://github.com/NicholasBottone/FRCSim-Tourney-Runner/blob/master/example%20CSVs/schedule.csv) as an example.

3. Create a Google Sheet that you have edit access to for storing/sharing tournament data.  You can create as many worksheets/tabs inside of the spreadsheet as you want, but there must be one sheet called "Ranks" and one sheet called "Match Breakdowns".  Decorate/format the sheet as you wish.

4. Create a Google Cloud Platform project and enable both the Google Drive API and Google Sheets API.  Afterwards, click on credentials and create a "Service account".  Name the service account whatever you want.  Take note of the service account's email address: share your original Google Sheet with this email address and provide edit access.  Skip over step two "Grant this service account access to project" by just pressing continue.  On step three, click "Create Key" and download a JSON key to your computer.  Add this JSON file to the same directory as the JAR.

5. Edit both srcPull.py and srcPush.py to include the name of your JSON key file and your Google Sheet.  Replace "KEY_FILE_GOES_HERE.json" with the exact name of your JSON key you just downloaded (be sure to include .JSON).  Replace "SPREADSHEET_NAME_GOES_HERE" with the exact name of your Google Sheet you just created.  Move both PY files to the same directory as the JAR.

6. Assemble a list of the players/teams participating, and put the player names and IDs into the "Ranks" sheet of the Google Sheet.
    - See [this file](https://github.com/NicholasBottone/FRCSim-Tourney-Runner/blob/master/example%20CSVs/teams.csv) as an example.

7. Add the headings (first row) to the "Match Breakdowns" sheet of the Google Sheet.
    - See [this file](https://github.com/NicholasBottone/FRCSim-Tourney-Runner/blob/master/example%20CSVs/matches.csv) as an example.

8. Create an empty folder named "TourneyData" in the same directory as the JAR.  This will be populated with data later.

9. Launch the SimTourney JAR executable.  To generate the initial match schedule press the "Refresh" button.  It will take five seconds for the app to synchronize with the Google Sheet (be sure not to edit the sheet during this 5 second period, or else changes will be lost).  Type "Q1" or "Q01" into the text field and press enter to initialize qualification match number one.  (This will send data to the "TourneyData" folder.)

10. Set your FRCSim game instance to output data files to either the "DataA" or "DataB" subdirectories inside the same directory as your JAR file.  Use both directories (one per server) if you are using two servers for your event.
    - Use `/SET OUTPUT_SCORE_FILES=<directory>` as a spectator to set game output score files.

#### Setting up OBS

1. Open [OBS](https://obsproject.com/).  Under Tools > Scripts, click the plus icon to add a Lua scirpt.  Browse and select "SimSync.lua".

2. Configure the script settings depending on how many servers you plan on using for your competition.  Browse to select the directories that the game uses to output score data.
    - Use `/SET OUTPUT_SCORE_FILES=<directory>` as a spectator to set game output score files.

3. Create and rearrange GDI+ text sources in your OBS scenes to display live game information.  The text sources must match the exact naming conventions of the script.
    - Text Source Naming Conventions for Sim Data 1:
      - "Match Timer", "Red Score", "Blue Score", "Red Penalty Points", "Blue Penalty Points", "Red Auto Points", "Blue Auto Points", "Red Teleop Points", "Blue Teleop Points", "Red Endgame Points", "Blue Endgame Points", "Red Power Cells", "Blue Power Cells", "Red OPR", "Blue OPR"
    - For Sim Data 2-4, simply append a space and the number to the name of the text source.
      - For example for Sim Data 2, a text source should be named "Match Timer 2".

4. Create and rearrange GDI+ text sources for tournament data to be displayed (such as match number).  For each statistic you are interested in, create a new text source, enable the "Read from file" option in its properties, and browse to link it with the associated TXT file in the folder "TourneyData".

#### Running a tournament

1. For each match, ensure that you type the current match number preceded by "Q" to the text field and press enter to initialize the match.

2. At the conclusion of the match, press "Save Ranks A" (if the data is stored in "DataA") or "Save Ranks B" (if the data is stored in "DataB") to finalize scores and calculate new rankings.  CSV files in the same directory as the JAR, TXT data files, and the Google Sheet will be automatically updated accordingly.

3. If you need to manually edit match data after the match has concluded (such as to override a penalty), you can make such a change in the "Match Breakdowns" sheet of the Google Sheet after saving ranks.  Individual point contributions (or "OPR") must be entered manually if you do not have a full match with six players (or else it will be inaccurate).  After manually updating something in the Google Sheet, press the "Refresh" on the app.
    - Note: If you make any manual changes to the "Ranks" sheet, these changes will be overridden the next time the program syncs.

4. To mark a player/team as a surrogate or disqualified for a particular match, you will need to edit their entry in `schedule.csv` locally on your machine.  To mark a player as a surrogate for a match, add an asterisk (`*`) to the end of their ID number in the correct row.  This will prevent their ranking score from being affected by that match's result.  To mark a player as disqualified (red carded) for a match, add an exclamation point (`!`) to the end of their ID number in the correct row.  This will prevent them from earning any ranking points from that match's result, but will decrease their overall average.  You will need to sync with the program for these changes to take effect.