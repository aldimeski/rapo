# Rapo v0.8.7.6 Change Log

## Annotation
A **page editor for the transfer params**, with a tab for each part of a param, its schedule and its runs, and the
**rename of a param**; **Clone job** and **Clone transfer**; a *Run history* tab in the editors of the jobs and the workflows, and the steps of a workflow one
below the other. A new API route, `rename-transfer`. No schema change and no new option of `rapo.ini`: the upgrade takes
the new source and restarts the server (see the [migration instructions](README.md)).

### Transfers

1. **The editor of a param is a page.** A click on the name of a param in the list of the transfers opens it
   (`/edit-transfer/<name>`), as a job opens; *New transfer* and the items *Edit param* and *Schedule in rapo* of the
   row menu open it too, on their tab (*Run history* of the menu still opens the runs in a dialog). It has the tabs:
   - **General**: the name, where the param is kept (*File in param_dir* or *Database*), the description (database
     params), the parameters rapo does not know, and what names the param (groups, jobs, workflows, the crontab).
   - **Source**, **SFTP**, **Filter**, **Checks**, **Compression**, **Archive**, **Log**, **Notification**: the
     parameters of that part, with *Add a parameter* and `-` as before; the tab shows how many have a value.
   - **Text**: the `.param` text with its comments; a change shows on the other tabs, and theirs here.
   - **Schedule**: the schedule in rapo, which was a dialog, saved with the rest.
   - **Run history**: the runs of the param with the log of the one picked, reloaded while the tab is open; a run that
     waits or runs can be canceled there.

   *Save*, *Apply* (Ctrl+S), *Check* and *Cancel* work as in the other editors, and leaving with unsaved changes asks
   first. The dialog of the schedule is gone; a job of type TRANSFER keeps its *Edit param...* dialog, which works while
   the transfers are switched off.
1. **The editor of a group of transfers is a page.** A click on the name of a group (or *New group*, *Edit group*)
   opens it (`/edit-transfer-group/<name>`) instead of a dialog, with the tabs **General** (name for a new group,
   description, *On*, overlap, e-mail on failure), **Transfers** (the order, add, take out; a click on a transfer opens
   its editor), **Schedule** and **Run history** (saved group only). *Run history* of the row menu still opens the runs
   in a dialog.
1. **Moving from the editor.** Changing *Kept in* on the *General* tab and saving moves the param, with the same check
   and warning as *Move to the database* / *Move to a file* of the row menu.
1. **Renaming a param.** The name on the *General* tab can be changed. The schedule, the runs and their log lines go
   with the param, and so do the groups it is a step of. The jobs that run it and the jobs and workflows whose condition
   *Run status* waits for it are changed too (a new version of each), after the editor names them and asks. A param the
   crontab starts is not renamed (the crontab and its scripts name its file), and neither is a transfer that runs or
   waits, nor to a name in use. API: `POST /api/rename-transfer` (*Datasources: Edit*); `GET /api/get-transfer` also
   lists what names the param.

1. **Clone transfer.** The row menu of a param has *Clone transfer*: the editor opens a new param that is a copy of it
   (the text with its comments, the place, the description and the schedule), named `<name>_CLONE`. Its schedule is
   copied but switched off, so the copy does not run with the original; groups and runs are not copied. Nothing is
   saved until *Save* or *Apply*.

### Jobs and workflows

1. **Clone job.** The row menu of a job has *Clone job*: the editor opens a new job that is a copy of it (parts,
   parameters, description, address, timeout, overlap and schedule), named `<name>_CLONE` and switched off, so it does
   not run on the schedule of the original. Nothing is saved until *Save* or *Apply*. The secret values are copied on
   the server: `save-job` takes `clone_from`, and a masked value is read from that job, never sent to the browser.
1. **Run history tab in the job editor.** A saved job has a *Run history* tab after *Versions*: its runs, latest first,
   with the status, the time it was queued, the duration, the trigger and the stage, and the log of the run picked. It
   is the view of the *Run history* dialog of the job, in the editor: the filter *Hide runs stopped by a condition*,
   *Refresh*, and *Cancel the run* for a run that waits or runs. It reloads every 3 seconds while the tab is open, and
   not while another tab is. A token that can only view jobs can read it too.
1. **Run history tab in the workflow editor.** The same for a saved workflow: its runs, the steps of the run picked,
   each with the run of its job, and the log of the workflow or of a step.
1. **Steps one below the other.** The *Steps* column of the *Workflows* tab of the *Jobs* page lists the jobs of a
   workflow one per line, numbered in the order they run, instead of on one line.

### Fixes

1. The dialog with the runs of every job (*All runs* on the *Jobs* tab) was titled *Runs of*; it is *Runs of every job*.

### Code

1. The bodies of the runs dialogs are components of their own, `JobRunsView.vue`, `WorkflowRunsView.vue` and
   `TransferRunsView.vue`, used by the dialogs and by the tabs of the editors.
1. `TransferEdit.vue` is the editor page of a param; `TransferParamTable.vue` can show one group of the catalogue.
   `TransferScheduleDialog.vue` is removed.
1. `TransferGroupEdit.vue` is the editor page of a group, `TransferGroupRunsView.vue` the body of its runs dialog and of
   its *Run history* tab; `TransferGroupEditDialog.vue` is removed.
1. The rename: `store.rename` and `has_active_run` (`rapo/transfer/store.py`), `group_store.rename_param`,
   `job store.rename_transfer` / `read_transfer_references`, `workflow_store.rename_transfer` /
   `read_transfer_waits`, `definition.transfer_references` / `rename_transfer`, with tests.
1. A test of the groups of transfers (`test_a_failed_transfer_stops_the_group`) failed now and then: it could read the
   run just before its mail status was written. It now reads the run only after the manager has let go of it.
