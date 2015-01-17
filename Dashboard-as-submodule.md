## Create submodule

`git submodule add https://github.com/buildtimetrend/dashboard.git static/dashboard --name dashboard`

## Install changes from original repo

`git submodule foreach git pull origin master`

More info : http://stackoverflow.com/questions/5828324/update-git-submodule