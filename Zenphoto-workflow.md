This page describes the workflow adopted by the Zenphoto team. The document uses terminology from the GUI GitHub for Windows/Mac.

# Published branches
## Master
The _master branch_ contains the production version of Zenphoto. That is it is the current Zenphoto release. Tags in the branch mark specific "released" versions of Zenphoto code, There will be a tag for the major releases as well as for the support releases within that release. 

This branch replaces the "trunc nightly builds". Users needing fixes not yet in support releases should download the current _master_ branch. Bug fixes are applied only to the head of this branch. 

## _Release development_
There will be one or more branches containing development for the next major release. These will be named for the release targeted. E.g. the _1.4.5_ branch contains the current state of the Zenphoto 1.4.5 release. The only tagging of these development releases would be for _beta_ versions.

## _Feature development_
There may be published branches off a _release development_ branch for feature development. This would occur when the team feels that co-operative work on the feature is required, such as for extended testing. These branches will be named after the feature they contain.

# _Unpublished (local)_ branches
Since the Zenphoto team is quite small, most developmen is done locally by individual developers. These features will not show up in a _Feature development_ branch until the developer feels he has finished or that co-operative development is warranted.

## Localization
Language translation is typically done by individual translators. When no co-operative translation effort is in place, the translator need not maintain any branches, published or otherwise. Instead changes are made locally and committed directly to the appropriate published branch.

## Bug fixes
Most bug fixes are small developments and do not require branches. It is up to the developer to decide if a branch should be created (published or not) or if the changes should simply be committed and merged with the Master branch.

# Workflow
_Release development_ is done in branches off the Master. Bug fixes are applied to the Master. _Feature development_ branches should be _rebased_ to the head of the Master at least every time a support release is tagged. If the bug fix is significant a _rebase_ should be performed once the fix is committed. _Feature development_ branches are optional and triggered when co-operative development is required. These will be branches off the associated _Release development_ branch. _Rebasing_ of these branches is at the disgression of the developer assigned the feature.

# GitHub _Issues_
The team will use the GitHub _Issues_ facility to track both bugs and feature requests. While we do monitor the support forum, that venue does not provide any tracking capability. Any user wishing to insure his problem/request is acted upon needs to document it in an _Issue_.

# Zenphoto release process
Releases are made against the Master branch. Typically the Zenphoto team makes major releases on a six month cycle and support releases every month. This schedule may change as need dictates.

1. Update the Zenphoto version define 
 * Set to reflect the release, e.g. 1.4.4 => 1.4.4.1 for the first support release.
 * Commit to the master branch.
1. Tag the master branch with the release number.
 * `git tag  -a  -m”version 1.4.4 Beta” v1.4.4Beta`
1. Push the tags to the repository
 * `git push --tags`
1. Rebase development releases to the new Master head. (Note: rebasing may occur more often as indicated by changes in the Master.)

1. Mark the old version "Deprecated" and the new version "Featured" "Type-Archive" and ("OpSys?-All" for the Zip/"OpSys?-Linux" for tar.gz)

1. Download links on the site front page are tied to the titlelink of the latest entry in the “release” news category. The link generates a <titlelink>.zip/.tar.gz download link to the google code page. So it is important the release post titlelinks always follow “zenphoto-1.4.2” so they match the archive file names.

1. Publish the release News post. Make it "Stick to top" and remove the sticky on older releases news articles. Don't forget to tweet it (we manually tweet because sometimes you wish to address another Tweeter so he is aware that we use his tool for example. This needs to be done via Twitter directly)

1. Purge the HTML cache so that the site index page refreshes with the new download links (an automatic option from the news article publication.)
 * Purge the RSS cache (our Facebook page gets the info from here).
 * Post a message on the Zenphoto Announce Google group and on the Google+ page.
 * Update Track
 * Mark the release as Released (both verions and milestones).
 * Make it the default release for tickets. 
 * Make the next release the default milestone for tickets. 
 * Move any outstanding tickets for the release to the next milestone.




