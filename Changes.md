Changes that affect behaviour or expected functionality will be listed here. This does not list all commits - refer to git log for that.

* 2022-03-25 Added *discard_changes_before* so we can pretend that items moved back to the backlog hadn't actually started. Doing this is a poor practice but it's frequently requested. If you do use then then also add the *discarded_changes_report* so you can see how this impacted any metrics you generate.
* 2022-03-23 Changed quality notes to use tables instead of bullets for improved readability
* 2022-03-23 Improved the error messages in the case where we can't determine what status-category a particular status belongs to.
* 2022-03-23 Started tracking changes here
