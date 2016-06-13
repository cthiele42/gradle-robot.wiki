# Default behavior
By default the task _runrobot_ runs all test descriptions found in the directory _src/test/acceptancetest_ and stores resulting report in _build/robot-results_.

# Changing the output directory
By setting the task property _outputdir_ the output directory can be changed.
With the following line in the gradle script the reports will be stored in _build/my-reports_:

    runrobot.outputdir = 'build/my-reports' 