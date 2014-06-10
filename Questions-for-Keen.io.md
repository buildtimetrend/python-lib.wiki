* Can the formatting of the date/time on the X-axis be customized? Fe. 2 Jun or 2/6 (instead of 6/2)
* Is it possible to define a series with something else than date/time info on the X-axis?
* Is it possible to use the result of one analysis as the input of another analysis.? Fe. If I want to calculate the average total duration of a build job, = average of sum of all stages of each build job : 
```JavaScript
var jobTotalBuildtime = new Keen.Metric("build_stages", {
  analysisType: "sum",
  timeframe: "last_7_days",
  targetProperty: "stage.duration",
  groupBy: "build.job"
});
```
and feed this result to another analysis, fe. : 
```JavaScript
var jobAverageTotalBuildtime = new Keen.Metric(jobTotalBuildtime, {
  analysisType: "average",
  targetProperty: "result",
});
```
or stack them : 
```JavaScript
var jobAverageTotalBuildtime = new Keen.Metric("build_stages", {
  analysisType: "average",
  targetProperty: "result",
  metric: {
    analysisType: "sum",
    timeframe: "last_7_days",
    targetProperty: "stage.duration",
    groupBy: "build.job"
  }
});
```
