# Scripts

- `init.sh` : sets required variables (logfile name, root-dir, ...)
- `timestamp.sh` : logs a timestamp (to a file) (combine efforts with https://github.com/travis-ci/travis-build/pull/199 ?)
- `analyse.sh` : calculates time spent between timestamps (lxml -> http://lxml.de/tutorial.html)
- `generate_trend.py` : create a trend from analysis results (current and previous) -> matplotlib : [example](http://matplotlib.org/examples/pylab_examples/stackplot_demo.html), [api doc](http://matplotlib.org/api/pyplot_api.html)

Each script (except init) should check if init was run.

# Files and data structures

## Timestamp file

filename : `timestamps.csv`

    "stage1",timestamp1
    "stage2",timestamp2
    "end",timestamp3

## Data file in `native` mode
Output of `analysis.sh`, filename : `trends/buildtimes.xml` :

    <builds>
      <build
          repo="ruleant/buildtime-trend"    # repo name (since version 0.1)
          build="1"                         # build id (since version 0.1)
          job="1.1"                         # job id (since version 0.1)
          result="passed"                   # build result : passed, failed (since version 0.1)
          branch="master"                   # repo branch (since version 0.1)
          started_at="2014-07-25T14:03:51Z" # timestamp when build started (since version 0.1)
          ci_platform="travis">             # Continuous integration platform : 
                                            #   travis, local, ... (since version 0.1)
         <stages>
           <stage
               name="stage1"                # stage name (since version 0.1)
               duration="value2_1" />       # stage duration [sec] (since version 0.1)
           ...
         </stages>
      </build>
      ...
    <builds>

## Data structures in `keen` mode
Sent to Keen.io by `analysis.sh`.
### Event collection `build_stages` :

    {
        "buildtime_trend": {
            "project_name": "ruleant/getback_gps",
            "version": "0.1",
            "schema_version": "1"
        },
        "keen": {
            "timestamp": "2014-08-01T15:58:37.920Z",
            "created_at": "2014-08-01T15:58:37.920Z",
            "id": "53dbb92de8617004ebf77863"
        },
        "build": {
            "repo": "ruleant/getback_gps",
            "branch": "test_btt_release",
            "build": "412",
            "job": "412.2",
            "result": "passed",
            "started_at": "2014-08-01T15:52:11Z",
            "finished_at": "2014-08-01T15:58:35",
            "duration": 299,
            "ci_platform": "travis"
        },
        "stage": {
            "name": "test",
            "finished_at": "2014-08-01T15:58:35",
            "started_at": "2014-08-01T15:57:36",
            "duration": 59
        }
    }    

### Event collection `builds` :

    {
        "buildtime_trend": {
            "project_name": "ruleant/buildtime-trend",
            "version": "0.1",
            "schema_version": "1"
        },
        "keen": {
            "timestamp": "2014-08-02T13:58:00.528Z",
            "created_at": "2014-08-02T13:58:00.528Z",
            "id": "53dcee6873f4bb3f9d02c519"
        },
        "build": {
            "repo": "ruleant/buildtime-trend",
            "branch": "master",
            "build": "196",
            "job": "196.1",
            "result": "passed",
            "started_at": "2014-08-02T13:56:34Z",
            "duration": 83,
            "ci_platform": "travis",
            "stages": [
                {
                     "name": "install",
                     "started_at": "2014-08-02T13:56:36",
                     "finished_at": "2014-08-02T13:57:53",
                     "duration": 77
                },
                {
                     "name": "tests",
                     "started_at": "2014-08-02T13:57:53",
                     "finished_at": "2014-08-02T13:57:55",
                     "duration": 2
                },
                {
                     "name": "coveralls",
                     "started_at": "2014-08-02T13:57:55",
                     "finished_at": "2014-08-02T13:57:59",
                     "duration": 4                  
                 }
            ]
        }
    }    

# Build/job properties

- **repo** : repo name _(since version 0.1 : native, keen)_
- **branch** : repo branch _(since version 0.1 : native, keen)_
- **build** : build id _(since version 0.1 : native, keen)_
- **job** : job id _(since version 0.1 : native, keen)_
- **result** : build result : passed, failed _(since version 0.1 : native, keen)_
- **started_at** : timestamp when build started _(since version 0.1 : native, keen)_
- **finished_at** : timestamp when build finished _(since version 0.1 : keen)_
- **duration** : build duration [sec] _(since version 0.1 : keen)_
- **ci_platform** : Continuous integration platform : travis, local, ... _(since version 0.1 : native, keen)_

## Future build properties :

- **language** : java, C, python, php, ... _(not implemented yet)_
- **language version** : openJDK 7, Python 2.7, PHP 5.5, ... _(not implemented yet)_
- **framework** : Spring, Android, Django, ... _(not implemented yet)_
- **buildtool** : make, ant, maven, gradle, ... _(not implemented yet)_
- **commit** _(not implemented yet)_


# Stage properties

- **name** : stage name _(since version 0.1 : native, keen)_
- **started_at** : timestamp when build started _(since version 0.1 : keen)_
- **finished_at** : timestamp when build finished _(since version 0.1 : keen)_
- **duration** : build duration [sec] _(since version 0.1 : keen)_