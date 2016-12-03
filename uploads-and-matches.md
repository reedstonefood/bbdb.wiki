## Uploads

When someone attempts to upload a game, once some basic checks have been made, an entry is created in the uploads table, and an upload ID is created. It records the file name, upload time, and who uploaded it - ie things related specifically to the act of uploading the file.

## Matches

If the upload is successful, then a match is created in the match table. It has a link to the upload id. In the database, it contains things about the match - who played, when it was played and so on. Note how this differs from the information stored on an upload.

Sometimes an upload fails (corrupt files? safety checks fail?) in which case there will be an upload, but not a match.