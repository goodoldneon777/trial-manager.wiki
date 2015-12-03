# Bugs
* Create page not working on work server: undeclared variables. In m-trialInfo.php, declare trialName/startDate/etc. as blank strings when trialSeq is null.
* Closing 'success' dialogs should have the same effect as clicking 'OK'.
* Error holder is too wide for portrait mobile.

# Improvements
* Convert PHP connection string variables to environment variables.
* Add delete button to comments on update page. Currently, to delete a comment, the user has to clear the date and text of a comment.
* Add create_dt and update_dt fields to the trial table.
* Readonly version of the update page uses readonly input boxes, which have an ugly gray look. Replace them with something more visually appealing.

# Features
* Checkbox to hide trial from the main page. But will still be searchable.
* "Add Comment" button to view page.
* Footer.