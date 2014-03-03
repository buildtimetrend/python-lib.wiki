- init.sh : sets required variables (logfile name, root-dir, ...)
- timestamp.sh : logs a timestamp (to logfile)
- analyse.sh : calculates time spent between timestamps
- trend.sh : create a trend from analysis results (current and previous)

Each script (except init) should check if init was run.