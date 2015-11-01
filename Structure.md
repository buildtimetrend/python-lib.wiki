# Scripts (python-client)

- `init.sh` : sets required variables (logfile name, root-dir, ...)
- `timestamp.sh` : logs a timestamp (to a file) (combine efforts with https://github.com/travis-ci/travis-build/pull/199 ?)
- `analyse.py` : calculates time spent between timestamps (lxml -> http://lxml.de/tutorial.html)
- `generate_trend.py` : create a trend from analysis results (current and previous) -> matplotlib : [example](http://matplotlib.org/examples/pylab_examples/stackplot_demo.html), [api doc](http://matplotlib.org/api/pyplot_api.html)

Each script (except `init.sh`) checks if `init.sh` was run.

# Scripts (service)

- `service.py` : powers Buildtime Trend as a Service on Heroku, see [README.md](https://github.com/buildtimetrend/service/blob/master/README.md) for more information.
- `utils/start_worker.py` : starts the Celery worker executing jobs on the task queue, see [README.md](https://github.com/buildtimetrend/service/blob/master/README.md) for more information.

# Files and data structures

## Timestamp file

filename : `timestamps.csv`

    "stage1",timestamp1
    "stage2",timestamp2
    "end",timestamp3

## Data file in `native` mode
Output of `analysis.py`, filename : `trends/buildtimes.xml` :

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
Sent to Keen.io by `analysis.py` ([python-client](https://github.com/buildtimetrend/python-client)) or by [Buildtime Trend as a Service](https://github.com/buildtimetrend/service).

Structure of each eventtype : 

- **buildtime_trend**
  - **project_name** : project name is the unique identifier for this project, usually the repo name _(since version 0.1 : keen)_
  - ~~**version** : Buildtime trend version generating the data~~ _(since version 0.1 : keen, renamed to `lib_version` in version 0.2)_
  - **lib_version** : Buildtime trend library version generating the data _(since version 0.2 : keen, renamed from `version`)_
  - **client_version** : Buildtime trend client version generating the data _(since version 0.2 : keen)_
  - **client** : Name of Buildtime Trend client generating the data _(since version 0.2 : keen)_
  - **schema_version** : Version of the schema structure _(since version 0.1 : keen)_
- **keen** (added by Keen.io API)
  - **timestamp** : timestamp, equals to `created_at` if not specified
  - **created_at** : when the event was created
  - **id** : unique ID

In the `build_jobs` event collection, these are added : 

- **job** : see Build/job properties _(since version 0.1 : keen, renamed in version 0.2 (previously `build`))_
  - **stages** : list of stages _(since version 0.1 : keen)_
    - **stage** : see Stage properties _(since version 0.1 : keen)_

In the `build_stages` event collection, these are added : 

- **job** : see Build/job properties _(since version 0.1 : keen, renamed in version 0.2 (previously `build`))_
- **stage** : see Stage properties _(since version 0.1 : keen)_

In the `build_substages` event collection, these are added : 

- **job** : see Build/job properties _(since version 0.1 : keen, renamed in version 0.2 (previously `build`))_
- **stage** : see Stage properties _(since version 0.1 : keen)_


# Build/job properties

- **repo** : repo name _(since version 0.1 : native, keen)_
- **branch** : repo branch _(since version 0.1 : native, keen)_
- **build** : build id _(since version 0.1 : native, keen)_
- **job** : job id _(since version 0.1 : native, keen)_
- **result** : build result : passed, failed _(since version 0.1 : native, keen)_
- **worker** : CI worker information _(since version 0.2 : keen)_ : 
  - **hostname**: worker hostname _(since version 0.2 : keen)_
  - **os**: worker OS _(since version 0.2 : keen)_
- **started_at** : timestamp when build started, see `Timestamp properties` for structure _(since version 0.1, updated in version 0.2 : native, keen)_
- **finished_at** : timestamp when build finished, see `Timestamp properties` for structure _(since version 0.1, updated in version 0.2 : keen)_
- **duration** : build duration [sec] _(since version 0.1 : keen)_
- **ci_platform** : Continuous integration platform : travis, local, ... _(since version 0.1 : native, keen)_
- **build_trigger** : what triggered the build : push, pull_request _(since version 0.3 : keen)_
- **build_matrix** : build matrix parameters _(since version 0.3 : keen)_ : 
  - **language** : programming language, see [Travis CI documentation](http://docs.travis-ci.com/user/language-specific/) for full list _(since version 0.3 : keen)_
  - **language_version** : programming language version _(since version 0.3 : keen)_
  - **language_components** : language components, fe.: android_20 _(since version 0.3 : keen)_
  - **jdk** : Java JDK version (Java, Android, Groovy, Ruby, Scala), fe. : openjdk7 _(since version 0.3 : keen)_
  - **ghc** : Haskell compiler _(since version 0.3 : keen)_
  - **lein** : Lein version (Clojure) _(since version 0.3 : keen)_
  - **mono** : Mono version (C#, F#, Visual Basic) _(since version 0.3 : keen)_
  - **node_js** : Node JS version (Javascript) _(since version 0.3 : keen)_
  - **otp_release** : OTP release version (Erlang) _(since version 0.3 : keen)_
  - **rvm**: RVM version (Ruby, Objective-C) _(since version 0.3 : keen)_
  - **gemfile**: Gemfile (Ruby, Objective-C) _(since version 0.3 : keen)_
  - **os** : Operating system, fe. : linux, OS X _(since version 0.3 : keen)_
  - **compiler** : Compiler, fe. : clang, gcc _(since version 0.3 : keen)_
  - **parameters** : extra build matrix environment parameters _(since version 0.3 : keen)_
  - **xcode_sdk** : Objective-C SDK _(since version 0.3 : keen)_
  - **xcode_scheme** : Objective-C Scheme _(since version 0.3 : keen)_
  - **xcode_project** : Objective-C project _(since version 0.3 : keen)_
  - **xcode_workspace** : Objective-C workspace _(since version 0.3 : keen)_
  - **summary** : Concatenation of all build matrix parameters into one string _(since version 0.3 : keen)_
- **pull_request** : pull request information _(since version 0.3 : keen)_
  - **is_pull_request** : true, false _(since version 0.3 : keen)_
  - **title** : Pull request title _(since version 0.3 : keen)_
  - **number** : Pull request number _(since version 0.3 : keen)_

## Future build properties :

- **language** : java, C, python, php, ... _(not implemented yet)_
- **language version** : openJDK 7, Python 2.7, PHP 5.5, ... _(not implemented yet)_
- **framework** : Spring, Android, Django, ... _(not implemented yet)_
- **buildtool** : make, ant, maven, gradle, ... _(not implemented yet)_
- **commit** _(not implemented yet)_

# Stage properties

- **name** : stage name _(since version 0.1 : native, keen)_
- **started_at** : timestamp when build started, see `Timestamp properties` for structure _(since version 0.1, updated in version 0.2 : keen)_
- **finished_at** : timestamp when build finished, see `Timestamp properties` for structure _(since version 0.1, updated in version 0.2 : keen)_
- **duration** : build duration [sec] _(since version 0.1 : keen)_

# Timestamp properties

- **timestamp** : iso formatted timestamp _(since version 0.2 : keen)_
- **year** : Year as 4 digit number _(since version 0.2 : keen)_
- **month** : Month as 2 digit number, with leading zero (01, 02, ..., 11, 12) _(since version 0.2 : keen)_
- **month_full_en** : Full name of the month in en_US (Januari, Februari, ...) _(since version 0.2 : keen)_
- **month_short_en** : Abbreviated name of the month in en_US (Jan, Feb, ...) _(since version 0.2 : keen)_
- **day_of_month** : Day of the month as 2 digit number, with leading zero (01, 02, ..., 30, 31) _(since version 0.2 : keen)_
- **day_of_week** : Day of week as a number (0 = Sunday, 1 = Monday, ..., 6 = Saturday) _(since version 0.2 : keen)_
- **day_of_week_short_en** : Abbreviated name of day of the week in en_US (Mon, Tue, ...) _(since version 0.2 : keen)_
- **day_of_week_full_en** : Full name of day of the week in en_US (Sunday, Monday, ...) _(since version 0.2 : keen)_
- **hour_24** : Hour in 24-hour format as 2 digit number, with leading zero (00, 01, ..., 22, 23) _(since version 0.2 : keen)_
- **hour_12** : Hour in 12-hour format as 2 digit number, with leading zero (01, 02, ..., 11, 12) _(since version 0.2 : keen)_
- **hour_ampm** : AM/PM _(since version 0.2 : keen)_
- **minute** : Minute as 2 digit number, with leading zero (00, 01, 02, ..., 58, 59) _(since version 0.2 : keen)_
- **second** : Second as 2 digit number, with leading zero (00, 01, 02, ..., 58, 59) _(since version 0.2 : keen)_

### Event collection `build_stages` or `build_substages` example :

    {
        "buildtime_trend": {
            "project_name": "ruleant/getback_gps",
            "client": "buildtimetrend/service",
            "client_version": "0.2-dev",
            "lib_version": "0.2-dev",
            "schema_version": "2"
        },
        "keen": {
            "timestamp": "2014-08-22T15:01:49.782Z",
            "created_at": "2014-08-22T15:01:49.782Z",
            "id": "53f75b5d7d8cb9684aa6a904"
        },
        "job": {
            "result": "passed",
            "finished_at": {
                "timestamp": "2014-08-22T15:01:46",
                "day_of_week_short_en": "Fri",
                "day_of_month": "22",
                "day_of_week": "5",
                "month": "08",
                "month_full_en": "August",
                "second": "46",
                "month_short_en": "Aug",
                "year": "2014",
                "hour_24": "15",
                "hour_12": "03",
                "day_of_week_full_en": "Friday",
                "minute": "01",
                "hour_ampm": "PM"
            },
            "worker": {
                "hostname": "worker-linux-docker-1bb6ca34.prod.travis-ci.org",
                "os": "travis-linux-5"
            },
            "repo": "ruleant/getback_gps",
            "job": "438.2",
            "build": "438",
            "branch": "test_travis_cache",
            "duration": 522,
            "ci_platform": "travis",
            "started_at": {
                "timestamp": "2014-08-22T14:51:15+00:00",
                "day_of_week_short_en": "Fri",
                "day_of_month": "22",
                "day_of_week": "5",
                "month": "08",
                "month_full_en": "August",
                "second": "15",
                "month_short_en": "Aug",
                "year": "2014",
                "hour_24": "14",
                "hour_12": "02",
                "day_of_week_full_en": "Friday",
                "minute": "51",
                "hour_ampm": "PM"
            }
        },
        "stage": {
            "name": "update_javadoc",
            "duration": 31,
            "finished_at": {
                "timestamp": "2014-08-22T15:01:46",
                "day_of_week_short_en": "Fri",
                "day_of_month": "22",
                "day_of_week": "5",
                "month": "08",
                "month_full_en": "August",
                "second": "46",
                "month_short_en": "Aug",
                "year": "2014",
                "hour_24": "15",
                "hour_12": "03",
                "day_of_week_full_en": "Friday",
                "minute": "01",
                "hour_ampm": "PM"
            },
            "started_at": {
                "timestamp": "2014-08-22T15:01:15",
                "day_of_week_short_en": "Fri",
                "day_of_month": "22",
                "day_of_week": "5",
                "month": "08",
                "month_full_en": "August",
                "second": "15",
                "month_short_en": "Aug",
                "year": "2014",
                "hour_24": "15",
                "hour_12": "03",
                "day_of_week_full_en": "Friday",
                "minute": "01",
                "hour_ampm": "PM"
            },
       }
  }    

### Event collection `build_jobs` example :

    {
        "buildtime_trend": {
            "project_name": "ruleant/buildtime-trend",
            "client": "buildtimetrend/service",
            "client_version": "0.2-dev",
            "lib_version": "0.2-dev",
            "schema_version": "2"
        },
        "keen": {
            "timestamp": "2014-08-22T10:20:15.295Z",
            "created_at": "2014-08-22T10:20:15.295Z",
            "id": "53f7195fc9e16340d0eed747"
        },
        "job": {
            "result": "passed",
            "started_at": {
                "timestamp": "2014-08-22T10:17:44+00:00",
                "day_of_week_short_en": "Fri",
                "day_of_month": "22",
                "day_of_week": "5",
                "month": "08",
                "month_full_en": "August",
                "second": "44",
                "month_short_en": "Aug",
                "year": "2014",
                "hour_24": "10",
                "hour_12": "10",
                "day_of_week_full_en": "Friday",
                "minute": "17",
                "hour_ampm": "AM"
            },
            "finished_at": {
                "timestamp": "2014-08-22T10:20:12",
                "day_of_week_short_en": "Fri",
                "day_of_month": "22",
                "day_of_week": "5",
                "month": "08",
                "month_full_en": "August",
                "second": "12",
                "month_short_en": "Aug",
                "year": "2014",
                "hour_24": "10",
                "hour_12": "10",
                "day_of_week_full_en": "Friday",
                "minute": "20",
                "hour_ampm": "AM"
            },
            "worker": {
                "hostname": "worker-linux-docker-1bb6ca34.prod.travis-ci.org",
                "os": "travis-linux-5"
            },
            "repo": "ruleant/buildtime-trend",
            "job": "252.1",
            "build": "252",
            "branch": "master",
            "duration": 145,
            "ci_platform": "travis"
            "stages": [
                {
                    "duration": 136,
                    "finished_at": {
                        "timestamp": "2014-08-22T10:20:03",
                        "day_of_week_short_en": "Fri",
                        "day_of_month": "22",
                        "day_of_week": "5",
                        "month": "08",
                        "month_full_en": "August",
                        "second": "03",
                        "month_short_en": "Aug",
                        "year": "2014",
                        "hour_24": "10",
                        "hour_12": "10",
                        "day_of_week_full_en": "Friday",
                        "minute": "20",
                        "hour_ampm": "AM"
                    },
                    "started_at": {
                        "timestamp": "2014-08-22T10:17:47",
                        "day_of_week_short_en": "Fri",
                        "day_of_month": "22",
                        "day_of_week": "5",
                        "month": "08",
                        "month_full_en": "August",
                        "second": "47",
                        "month_short_en": "Aug",
                        "year": "2014",
                        "hour_24": "10",
                        "hour_12": "10",
                        "day_of_week_full_en": "Friday",
                        "minute": "17",
                        "hour_ampm": "AM"
                    },
                    "name": "install"
               },
               {
                    "duration": 5,
                    "finished_at": {
                         "timestamp": "2014-08-22T10:20:08",
                        "day_of_week_short_en": "Fri",
                        "day_of_month": "22",
                        "day_of_week": "5",
                        "month": "08",
                        "month_full_en": "August",
                        "second": "08",
                        "month_short_en": "Aug",
                        "year": "2014",
                        "hour_24": "10",
                        "hour_12": "10",
                        "day_of_week_full_en": "Friday",
                        "minute": "20",
                        "hour_ampm": "AM"
                   },
                   "started_at": {
                        "timestamp": "2014-08-22T10:20:03",
                        "day_of_week_short_en": "Fri",
                        "day_of_month": "22",
                        "day_of_week": "5",
                        "month": "08",
                        "month_full_en": "August",
                        "second": "03",
                        "month_short_en": "Aug",
                        "year": "2014",
                        "hour_24": "10",
                        "hour_12": "10",
                        "day_of_week_full_en": "Friday",
                        "minute": "20",
                        "hour_ampm": "AM"
                    },
                    "name": "tests"
                }
            ],
        }
    }        