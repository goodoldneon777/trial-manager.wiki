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
..* trial_grp table will hold info about the trial groups (very similar to the trial table). It'll have 1 row per trial group.
..* trial_grp_children table will hold the children trial(s) of the trial group (trial_seq, trial_name, trial_start_dt, trial_end_dt). It'll have multiple rows per child group.
..* Trials can be children on multiple trial groups.
..* Trial groups will basically be a centralized "view" of multiple trials, so they'll only have readonly access to individual trials.