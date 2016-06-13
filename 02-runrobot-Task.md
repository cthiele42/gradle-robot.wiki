# Default behavior
By default the task _runrobot_ search for robot test descriptions in the directory _src/test/acceptancetest_ and stores resulting reports in _build/robot-results_.

# Changing the output directory
By setting the task property _outputdir_ the output directory can be changed.
With the following line in the gradle script the reports will be stored in _build/my-reports_:

    runrobot.outputdir = 'build/my-reports' 