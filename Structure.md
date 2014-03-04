- init : sets required variables (logfile name, root-dir, ...)
- timestamp : logs a timestamp (to a file)
- analyse : calculates time spent between timestamps
- trend : create a trend from analysis results (current and previous) -> http://matplotlib.org/examples/pylab_examples/stackplot_demo.html

Each script (except init) should check if init was run.


Timestamp file :

    <timestamps>
      <timestamp id="name1">timestamp1</timestamp>`
      <timestamp id="name2">timestamp2</timestamp>
      <timestamp id="end">timestamp3</timestamp>
    </timestamps>`

Trend file (output of analysis):

    <builds>
      <build id="build1">
         <stages>
           <stage id="name1" duration="value1_1" />
           <stage id="name2" duration="value1_2" />
         </stages>
      </build>
      <build id="build2">
         <stages>
           <stage id="name1" duration="value2_1" />
           <stage id="name2" duration="value2_2" />
         </stages>
      </build>
    <builds>