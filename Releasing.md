## Set release version

* In `README.md` (increment version) :
- update release shield (and adjust download link)
- update download instructions : `git clone https://github.com/ruleant/buildtime-trend.git --branch v0.1`
- update Travis CI example (only for repo `service` and `python-client`)

Remove `-dev` from version tag

* In `buildtimetrend/__init__.py` (only for repo `python-lib`): 

VERSION = "0.1"

* Only for repo `dashboard`

  - `index.html`
  - `stats.html`
  - `projects.html`

update version at bottom of page

* In `ChangeLog` : 

`v0.1 (released on 4Aug2014)` (add release date)

## Merge code to release branch

* `git checkout release`
* `git merge master`

## Create tag

`git tag v0.1` or use [github interface](https://github.com/ruleant/getback_gps/releases/new) (vX.Y is the version/tag name)

Remember to create the tag with the release branch as base.

## Set next development version (in master)

`git checkout master`

* In README.md (increment version) :
- update dev shield (and adjust download link)

Increment version and add `-dev`

* In `buildtimetrend/__init__.py` : 

VERSION = "0.2-dev"

* In `trends/index.html` : 

update version at bottom of page

* Add to `ChangeLog` : 

`v0.2 (not released yet)`
