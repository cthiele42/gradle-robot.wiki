# Installation
The plugin is published on the [Gradle Plugin Portal](https://plugins.gradle.org/plugin/org.roboscratch.robot).
Simply add the following to your gradle script to be able to use the gradle-robot plugin:

    plugins {
      id "org.roboscratch.robot" version "0.1.0"
    }

# Simplest way to run Robot tests
Put some robot tests under _src/test/acceptancetest_ and execute the task _runrobot_.
The test reports will be stored in _build/robot-results_.

... more about the [runrobot Task](02-runrobot-Task)

# Generating keyword library documentation
The task _libdoc_ generates keyword library documentation. To generate the HTML documentation for all provided libraries, simply add the following line to your gradle script

    libdoc.addAllProvided()

and execute the task _libdoc_.
The library documentation will be stored in _build/robot-libdoc_.

... more about the [libdoc Task](03-libdoc-Task)