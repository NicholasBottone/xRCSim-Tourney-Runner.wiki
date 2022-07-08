After creating a Google Cloud Platform (GCP) service account and downloading a private key as a JSON file, you will want to look for two specific strings within the file. You are looking for the private key and the client email.

* Make sure the proper private key and client email are saved in your `.env` file.
* Share (with editing access) the desired Google Sheet with the client email.
* Copy the sheet id from the Google Sheets URL. For example, if the URL is `https://docs.google.com/spreadsheets/d/1YN8b-bpMoQTo_GTl2xIxl0VwrHN_BnM0j4s0nMCxcvA/edit`, then the sheet id is `1YN8b-bpMoQTo_GTl2xIxl0VwrHN_BnM0j4s0nMCxcvA`. Make sure the proper sheet id is saved in your `.env` file.

For more information about how to set up your Google Sheet or your Google Cloud Platform (GCP) service account, see the [main set-up guide](https://github.com/NicholasBottone/xRCSim-Tourney-Runner/wiki/How-to-run-an-event).