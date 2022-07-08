## Setting up for the competition

1. Generate a qualification match schedule. I recommend using [MatchMaker by Idle Loop](https://idleloop.com/matchmaker/download.php) or [Cheesy Arena by Team 254](https://github.com/Team254/cheesy-arena). Save the raw schedule file.

2. Create a Google Sheet that you have edit access to for storing/sharing tournament data.

3. Create a Google Cloud Platform project and enable both the Google Drive API and Google Sheets API. Afterwards, click on credentials and create a "Service account". Name the service account whatever you want. Take note of the service account's email address: share your original Google Sheet with this email address and provide edit access. Skip over step two "Grant this service account access to project" by just pressing continue. On step three, click "Create Key" and download a JSON key to your computer.

4. Download the latest release or the latest pre-release executable for your operating system. You can find these linked in the [readme](https://github.com/NicholasBottone/xRCSim-Tourney-Runner#readme).

5. Copy the file [`.env.example`](https://github.com/NicholasBottone/xRCSim-Tourney-Runner/blob/main/.env.example) and name it `.env`. Put this file in the same directory as your executable. Fill in the necessary environment variables with information about your GCP JSON key and your Google Sheet. You can find `GOOGLE_SHEET_CLIENT_EMAIL` as `client_email` and `GOOGLE_SHEET_PRIVATE_KEY` as `private_key` in the key JSON. Your `GOOGLE_SHEET_DOC_ID` is the long string of characters from the URL of the Google Sheet.

6. Run the executable (either by double-clicking or by running from the terminal).

7. Two tabs should automatically be created in the Google Sheet: "Schedule" and "Matches".  Paste your generated match schedule into the "Matches" tab after replacing the numbers with player names. You can create as many worksheets/tabs inside of the spreadsheet as you want as long as you do not modify these two critical tabs. Decorate/format the sheet as you wish. You will likely want to set up formulas in your spreadsheet to calculate rankings and other statistics.

8. Set your xRC Sim game instance to output data files to either the "Data1" or "Data2" subdirectories inside the same directory as your executable.  Use both directories (one per server) if you are using two servers for your event.
    - Use `/SET OUTPUT_SCORE_FILES=<directory>` as a spectator to set game output score files.
    - As an admin spectator, you can alternatively click the admin menu and then click the output files button to set the directory.

## Setting up OBS

1. Open [OBS](https://obsproject.com/). Under Tools > Scripts, click the plus icon to add a Lua script. Browse and select "SimSync.lua".

2. Configure the script settings depending on how many servers you plan on using for your competition. Browse to select the directories that the game uses to output score data.
    - Use `/SET OUTPUT_SCORE_FILES=<directory>` as a spectator to set game output score files.

3. Create and rearrange GDI+ text sources in your OBS scenes to display live game information. The text sources must match the exact naming conventions of the script.
    - Text Source Naming Conventions for Sim Data 1:
      - "Match Timer", "Red Score", "Blue Score", "Red Penalty Points", "Blue Penalty Points", "Red Auto Points", "Blue Auto Points", "Red Teleop Points", "Blue Teleop Points", "Red Endgame Points", "Blue Endgame Points", "Red Cargo", "Blue Cargo", "Red-OPR", "Blue-OPR", "Red RP", "Blue RP", "Red Result", "Blue Result", "Red Hang", "Blue Hang", "OPR"
    - For Sim Data 2-4, simply append a space and the number to the name of the text source.
      - For example for Sim Data 2, a text source should be named "Match Timer 2".

4. Create and rearrange GDI+ text sources for tournament data to be displayed (such as match number). For each statistic you are interested in, create a new text source, enable the "Read from file" option in its properties, and browse to link it with the associated TXT file in the folder "TourneyData".

## Running a tournament

Follow the CLI tool prompts to run matches and save match data during the tournament.

For best efficiency, run two separate fields (one for odd-numbered matched, the other for even). This way, players can be joining the other server while the previous match is being played, and are ready when it is time for their match.

The CLI tool has a REPL loop that continuously prompts you whether you would like to save the match data on field 1 or field 2 -- you will want to choose these options after the match has finished play (when it is time to put the match in the books). Make sure the match number is accurate -- if it is inaccurate, you should use the "Set match number" option to fix it.