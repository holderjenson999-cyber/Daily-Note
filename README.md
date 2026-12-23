# Daily Note
A personal desktop work-log app. It lets the user back up the app's own data file to the user's own Google Drive.

## Privacy
- The app signs in with Google only to (1) show the user's email address and (2) save and restore one backup file ("DailyNote-backup.json") in the user's own Google Drive, using the drive.file permission.
- No data is sent to or stored on any server of the developer. All data stays on the user's computer and the user's own Google Drive.
- The app never reads other files in Drive, and no data is shared with third parties.
