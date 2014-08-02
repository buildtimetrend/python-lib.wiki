- init : sets required variables (logfile name, root-dir, ...)
- timestamp : logs a timestamp (to a file) (combine efforts with https://github.com/travis-ci/travis-build/pull/199 ?)
- analyse : calculates time spent between timestamps (lxml -> http://lxml.de/tutorial.html)
- generate_trend : create a trend from analysis results (current and previous) -> matplotlib : [example](http://matplotlib.org/examples/pylab_examples/stackplot_demo.html), [api doc](http://matplotlib.org/api/pyplot_api.html)

Each script (except init) should check if init was run.

Timestamp file (csv):

    "stage1",timestamp1
    "stage2",timestamp2
    "end",timestamp3

Timestamp file (xml):

    <timestamps>
      <timestamp stage="stage1">timestamp1</timestamp>
      <timestamp stage="stage2">timestamp2</timestamp>
      <timestamp stage="end">timestamp3</timestamp>
    </timestamps>

Trend file (output of analysis):

    <builds>
      <build id="1">
         <stages>
           <stage name="stage1" duration="value1_1" />
           <stage name="stage2" duration="value1_2" />
         </stages>
      </build>
      <build id="2">
         <stages>
           <stage name="stage1" duration="value2_1" />
           <stage name="stage2" duration="value2_2" />
         </stages>
      </build>
      <build repo="ruleant/buildtime-trend" job="192.1" result="passed" branch="master" build="192" started_at="2014-07-25T14:03:51Z" ci_platform="travis">
<stages><stage duration="109" name="install"/><stage duration="5" name="tests"/><stage duration="4" name="coveralls"/></stages></build><build repo="ruleant/buildtime-trend" job="193.1" result="failed" branch="master" build="193" started_at="2014-07-29T16:50:27Z" ci_platform="travis"><stages><stage duration="140" name="install"/><stage duration="4" name="tests"/></stages></build><build repo="ruleant/buildtime-trend" job="194.1" result="passed" branch="master" build="194" started_at="2014-07-30T07:55:16Z" ci_platform="travis"><stages><stage duration="140" name="install"/><stage duration="4" name="tests"/><stage duration="6" name="coveralls"/></stages></build><build repo="ruleant/buildtime-trend" job="195.1" result="passed" branch="master" build="195" started_at="2014-07-30T08:04:41Z" ci_platform="travis"><stages><stage duration="115" name="install"/><stage duration="8" name="tests"/><stage duration="7" name="coveralls"/></stages></build>
    <builds>

# build properties

- platform (local, travis, shippable, ...)
- language (java, C, python, php, ...)
- language version (openJDK 7, Python 2.7, PHP 5.5, ...)
- framework (Spring, Android, Django, ...)
- buildtool (make, ant, maven, gradle, ...)
- repo
- commit