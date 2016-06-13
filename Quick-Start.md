# Installation
The plugin is published on the [Gradle Plugin Portal](https://plugins.gradle.org/plugin/org.roboscratch.robot).
Simply add the following to your gradle script to be able to use the gradle-robot plugin:

    plugins {
      id "org.roboscratch.robot" version "0.1.0"
    }

# Simplest way to run Robot tests
Put some robot tests under _src/test/acceptancetest_ and execute the task _runrobot_.
The test reports will be stored in _build/robot-results_.