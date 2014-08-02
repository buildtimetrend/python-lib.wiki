- init : sets required variables (logfile name, root-dir, ...)
- timestamp : logs a timestamp (to a file) (combine efforts with https://github.com/travis-ci/travis-build/pull/199 ?)
- analyse : calculates time spent between timestamps (lxml -> http://lxml.de/tutorial.html)
- generate_trend : create a trend from analysis results (current and previous) -> matplotlib : [example](http://matplotlib.org/examples/pylab_examples/stackplot_demo.html), [api doc](http://matplotlib.org/api/pyplot_api.html)

Each script (except init) should check if init was run.

Timestamp file (csv):

    "stage1",timestamp1
    "stage2",timestamp2
    "end",timestamp3

Trend xml file (output of analysis), native mode :

    <builds>
      <build
          repo="ruleant/buildtime-trend"    # repo name
          build="1"                         # build id
          job="1.1"                         # job id
          result="passed"                   # build result : passed, failed
          branch="master"                   # repo branch
          started_at="2014-07-25T14:03:51Z" # timestamp when build started
          ci_platform="travis">             # Continuous integration platform : travis, local, ...
         <stages>
           <stage
               name="stage1"                # stage name
               duration="value2_1" />       # stage duration [sec]
           ...
         </stages>
      </build>
      ...
    <builds>

# build properties

- platform (local, travis, shippable, ...)
- language (java, C, python, php, ...)
- language version (openJDK 7, Python 2.7, PHP 5.5, ...)
- framework (Spring, Android, Django, ...)
- buildtool (make, ant, maven, gradle, ...)
- repo
- commit