Using Robot Framework variable files and the Gradle daemon together will lead to an issue.
If the Gradle daemon is running with a robot framework using variable files an update to the variable files will not reflected in Robot Frameworks variables.
The Gradle daemon has to be stopped and the build has to be started again to bring the changes in the varaible file to the Robot Framework variables.
