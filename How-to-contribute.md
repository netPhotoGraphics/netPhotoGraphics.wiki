Because on my experience with the Zenphoto.org work flow I have concluded that the following workflow will be best suited for an easily managed software.

First you should fork ZenPhoto20 to your own personal repository. The fork function is at the upper right of the GitHub page. I recommend that you immediately go to settings on this fork and change its name. Otherwise it gets confusing on the desktop as to which repository is the original and which is the clone. I call my fork ZenPhoto20-DEV.

Now you can clone the fork to your desktop so you can make your changes to it. You can update your fork to the current ZenPhoto20 master build using the `update20` batch file. This way you keep your version current when changes are committed to the ZenPhoto20 master.

Once you are satisfied with your changes, make a "pull request" to update the ZenPhoto20 master. You can find the "pull request" link on the right sidebar of your repository. Click on the link, then on the "new pull request" button. The defaults for the request will make a request to pull your changes to the ZenPhoto20 master branch.

You can keep your fork up-to-date with ZenPhoto20 by executing the following Git commands:

git remote remove upstream
git remote add upstream https://github.com/ZenPhoto20/ZenPhoto20.git
git fetch upstream
git merge upstream/master