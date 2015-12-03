# Bugs
* Create page not working on work server: undeclared variables. In m-trialInfo.php, declare trialName/startDate/etc. as blank strings when trialSeq is null.
* Closing 'success' dialogs should have the same effect as clicking 'OK'.

# Improvements
* Convert PHP connection string variables to environment variables.
* Add create_dt and update_dt fields to the trial table.

# Features
* Checkbox to hide trial from the main page. But will still be searchable.
* "Add Comment" button to view page.
* Footer.