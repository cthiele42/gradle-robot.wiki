The _runrobot_ task is of type _org.roboscratch.gradle.RunRobot_.

# Overview
## Properties
Name | Description 
--- | ---
outputdir | The default is _build/robot-results_. The directory to store report and log files. Can be relative to the project directory. See [Robot Framework User Guide - Output Directory](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#output-directory)
data_sources | The default is _src/test/acceptancetest_. One or multiple test description files or directories containing test description files. Pathes can be relative to the project directory. A single string or an array of strings can be passed. See [Robot Framework User Guide - Specifying test data to be executed](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#specifying-test-data-to-be-executed)
variablefiles | One or multiple variable file pathes. Pathes can be relative to the project directory. A single string or an array of strings can be passed to this property. See [Robot Framework User Guide - Variable files](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#variable-files). See also [Issue: Variable files and Gradle daemon](50-Variable-files-and-Gradle-Daemon)
variables | One or multiple variable definitions. A single definition string or an array of defintion strings can be passed to this property. See [Robot Framework User Guide - Setting variables](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#setting-variables-in-command-line)
ignoreFailures | 
suites | 
suitename | 
suitedoc | 
metadata | 
tags | 
tests | 
rerunfailed | 
include | 
exclude | 
debugfile | 
outputpath | 
log | 


## Methods
The _runrobot_ task does not provide any method.

# Default behavior
By default the task _runrobot_ runs all test descriptions found in the directory _src/test/acceptancetest_ and stores resulting report in _build/robot-results_.

# Speedup through the Gradle daemon
Using the [Gradle daemon](https://docs.gradle.org/current/userguide/gradle_daemon.html) the plugin will make use of an already initialized Jython runtime environment for subsequent test runs. This will speedup test start rampups to less than a second.

# Changing the output directory
By setting the task property _outputdir_ the output directory can be changed.
With the following line in the gradle script the reports will be stored in _build/my-reports_:

    runrobot.outputdir = 'build/my-reports' 