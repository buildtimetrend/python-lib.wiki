# Scripts

- `init.sh` : sets required variables (logfile name, root-dir, ...)
- `timestamp.sh` : logs a timestamp (to a file) (combine efforts with https://github.com/travis-ci/travis-build/pull/199 ?)
- `analyse.sh` : calculates time spent between timestamps (lxml -> http://lxml.de/tutorial.html)
- `generate_trend.py` : create a trend from analysis results (current and previous) -> matplotlib : [example](http://matplotlib.org/examples/pylab_examples/stackplot_demo.html), [api doc](http://matplotlib.org/api/pyplot_api.html)

Each script (except init) should check if init was run.

# Files and data structures

## Timestamp file (`timestamps.csv`):

    "stage1",timestamp1
    "stage2",timestamp2
    "end",timestamp3

## Data file in `native` mode, output of `analysis.sh` (`trends/buildtimes.xml`) :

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

## Data structures in `keen` mode, logged by `analysis.sh`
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
        "result": "passed",
        "finished_at": "2014-08-01T15:58:35",
        "repo": "ruleant/getback_gps",
        "job": "412.2",
        "build": "412",
        "branch": "test_btt_release",
        "duration": 299,
        "started_at": "2014-08-01T15:52:11Z",
        "ci_platform": "travis"
    },
    "stage": {
        "duration": 59,
        "finished_at": "2014-08-01T15:58:35",
        "started_at": "2014-08-01T15:57:36",
        "name": "test"
    }
}    



# Build properties

- **repo** : repo name _(since version 0.1)_
- **build** : build id _(since version 0.1)_
- **job** : job id _(since version 0.1)_
- **result** : build result : passed, failed _(since version 0.1)_
- **branch** : repo branch _(since version 0.1)_
- **started_at** : timestamp when build started _(since version 0.1)_
- **ci_platform** : Continuous integration platform : travis, local, ... _(since version 0.1)_

## Future properties :

- **language** : java, C, python, php, ... _(not implemented yet)_
- **language version** : openJDK 7, Python 2.7, PHP 5.5, ... _(not implemented yet)_
- **framework** : Spring, Android, Django, ... _(not implemented yet)_
- **buildtool** : make, ant, maven, gradle, ... _(not implemented yet)_
- **commit** _(not implemented yet)_