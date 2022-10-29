We periodically deprecate some functionality to evolve the product to a better place. This page will explain what's changed and what you'll need to change in your config to make it work. In the simple case where something has just been renamed then the error message will tell you what to do. In other cases the explanation will be here.

***

# project, filter, and jql are no longer supported in the download section

This is a side effect of the fact that we need to know the board for every issue. If you really need this functionality then create a custom board in Jira that uses the filter you care about and specify that board in your config.

