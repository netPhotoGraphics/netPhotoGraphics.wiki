The strategies you can use are:

1. make changes directly to the local clone of the master branch. For translations this will probably work if no one else is working on the translation. But in general it is frowned on since it can result in conflicts that are hard to resolve given the GIT tools.

1. Create a local branch from the master and make your changes there. When you are done use the GIT merge functions to merge the local branch with the master. Again, you may get conflicts and if so, the resolution tools are fairly crude. But you can also abandon the merge and start over. Again not a very comfortable approach since you will have to recreate your changes.

1. Make a copy of the files from the master branch and make your edits to these. When you are done use a modern compare/merge tool to merge your changes into your up-to-date master branch. If you get errors pushing these changes, revert the changes, re-sync your local copy and again merge your changes with the updated repository. Push these changes. That should work, but if there are "fast and furious" changes going on in the areas you are changing you might want to wait for them to settle out and repeat the process.

I prefer strategy #3 because it allows me to use a modern GUI based compare-merge program so that I can see exactly what the conflicts are and (presumably) understand how to resolve them. #2 also works fine if you do not mind manually editing the conflicted files. GIT does flag the areas of conflict. In my opinion #1 is a disaster in most circumstances.