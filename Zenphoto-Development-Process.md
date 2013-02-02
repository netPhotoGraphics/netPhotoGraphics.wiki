This page describes the workflow adopted by the Zenphoto team. The document uses terminology from the GUI GitHub for Windows/Mac.

## Published branches
### Master
The _master branch_ contains the production version of Zenphoto. That is it is the current Zenphoto release. Tags in the branch mark specific "released" versions of Zenphoto code, There will be a tag for the major releases as well as for the support releases within that release. 

This branch replaces the "trunc nightly builds". Users needing fixes not yet in support releases should download the current _master_ branch. Bug fixes are applied only to the head of this branch. 

### _Release development_
There will be one or more branches containing development for the next major release. These will be named for the release targeted. E.g. the _1.4.5_ branch contains the current state of the Zenphoto 1.4.5 release. The only tagging of these development releases would be for _beta_ versions.

### _Feature development_
There may be published branches off a _release development_ branch for feature development. This would occur when the team feels that co-operative work on the feature is required, such as for extended testing. These branches will be named after the feature they contain.

## _Unpublished (local)_ branches
Since the Zenphoto team is quite small, most development is done locally by individual developers. These features will not show up in a _Feature development_ branch until the developer feels he has finished or that co-operative development is warranted.

### Localization
Language translation is typically done by individual translators. When no co-operative translation effort is in place, the translator need not maintain any branches, published or otherwise. Instead changes are made locally and committed directly to the appropriate published branch.

### Bug fixes
Most bug fixes are small developments and do not require branches. It is up to the developer to decide if a branch should be created (published or not) or if the changes should simply be committed and merged with the Master branch.

## Workflow
_Release development_ and _bug fixes_ must be done in branches off the Master (or the next release.) __Note__: It is important that you do not commit directly to the __master__ branch. We have tried to use _rebasing_ to keep migrate the fixes from the __master__ branch to the _development_ branch. Unfortunately that process becomes increasingly more resource consuming as you go along, to the point that a support release's worth of changes makes the process unmanageable. 

Create a branch to commit your changes. Publish the branch when you are ready to apply the changes to the repository. Then go to _GitHub_ and make one or more pull requests of your branch. For bug fixes that apply both to the current release and to the _development_ release you should create a pull request the __master__ branch and a second pull request for the _development_ branch. You may then merge the pull requests.

Zenphoto uses GitHub commit ids for its "release number". The id of the latest commit should be stored in the _zp-core/githead_ file whenever you have completed a series of development or bug fix commits. Setup triggers off this value to know that it needs to be re-run to perform any needed migration from older versions. In addition, this is a useful tag to know if the install a user is running contains particular fixes. 

## GitHub _Issues_
The team will use the GitHub _Issues_ facility to track both bugs and feature requests. While we do monitor the support forum, that venue does not provide any tracking capability. Any user wishing to insure his problem/request is acted upon needs to document it in an _Issue_.

## Zenphoto release process
Releases are made against the Master branch. Typically the Zenphoto team makes major releases on a six month cycle and support releases every month. This schedule may change as need dictates.

1. Update the Zenphoto version define 
 <br />Set to reflect the release, e.g. 1.4.4 => 1.4.4.1 for the first support release.
 <br />Update the release number to the _GitHead id_.
 <br />Commit to the master branch.
 <br /> 
The _DevTools_ repository `git_head` scripts will these steps.


1. Tag the master branch with the release number*. `git tag  -a  -m”Zenphoto version 1.4.4” zenphoto-1.4.4`
 <br />*Download links on the site front page are tied to the titlelink of the latest entry in the _changelog_ news category (Remember that the article should also be in the parent _news_ news category so our three main sections are kept). It important the _tags_ and the release post _titlelinks_ always follow `zenphoto-1.4.4` format so the links are correct.
 <br />Push the tags to the repository. `git push --tags` 
 <br /> 
The _DevTools_ repository `tag` script will do these steps.

1. Rebase development releases to the new Master head. Note:** rebasing may occur more often as indicated by changes in the Master.
<br />With the development branch active: 
<br />`git rebase master`
<br />`git pull`
<br />Your local copy of the development branch will now be merged and based from the head of the Master branch.
<br />If the if the bug fixes of the Master do not conflict with or have been applied to any development code the rebase can be done more speedily by `git rebase --strategy-option=theirs master` but be aware that this may omit conflicting bug fix changes. You should verify that all fixes are still present before commiting the merged rebase. The _DevTools_ repository `rebase` script will rebase with this mechanism.

1. Publish the release News post. 

 a. Make it "Stick to top" and remove the sticky on older releases news articles. 

 b. Post the article to the _Zenphoto-announce_ Google group and to tweet it. The _announce_ plugin will do the former and the _tweet_news_ the latter if you check the appropriate boxes in the article's _general_ box. 

 c. Post on the Zenphoto Google+ plage manually. You have to be logged in with your Google account. It is required that you have a G+ account and that you are administrator of the Zenphoto G+ page. You should see on the page a note to switch to it. Alternatively you can switch on the "pages" icon on the left sidebar as well. 

1. Purge the HTML cache so that the site index page refreshes with the new download links (an automatic option from the news article publication.)

1. Purge the RSS cache (our Facebook page gets the info from here).

1. Close the release milestone

1. Create a new milestone for the next release (if it has not already been created.) Create a new label for issues.

1. Move any outstanding tickets for the release to the next milestone.




