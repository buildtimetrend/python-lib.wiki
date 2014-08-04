## Set release version

* In README.md (increment version) :
- update release shield (and adjust download link)
- update download instructions : `git clone https://github.com/ruleant/buildtime-trend.git --branch v0.1`
- update travis sample

Remove `-dev` from version tag

* In buildtimetrend/tools.py
version = "0.1"

* In buildtimetrend/travis.py
'user-agent': 'buildtime-trend/0.1-dev'

* In test/tools_test.py:
self.project_info = {"version": "0.1", "schema_version": "1",

* In trends/index.html:
update version at bottom of page

* In ChangeLog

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

* In buildtimetrend/tools.py
version = "0.2-dev"

* In buildtimetrend/travis.py
'user-agent': 'buildtime-trend/0.2-dev'

* In test/tools_test.py:
self.project_info = {"version": "0.2-dev", "schema_version": "1",

* In trends/index.html:
update version at bottom of page

* Add to ChangeLog :

`v0.2 (not released yet)`
