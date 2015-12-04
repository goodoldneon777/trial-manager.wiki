# Bugs


# Improvements
* Convert PHP connection string variables to environment variables.
* Add create_dt and update_dt fields to the trial table.
* Readonly version of the update page uses readonly input boxes, which have an ugly gray look. Replace them with something more visually appealing.
* Add trial_name, trial_start_dt, and trial_end_dt to the trial_ht table.
* Hash index on trial_name. Indexes on start_dt and end_dt.
* Change date format on search and main pages.

# Features
* Checkbox to hide trial from the main page. But will still be searchable.
* "Add Comment" button to view page.
* Footer.
* Trial groups. Trial group info will be very similar to trial info, and trial groups will also be commentable. The key difference is that trial groups "contain" trials. Trial groups will have readonly-access to trials: trials are merely linked to.