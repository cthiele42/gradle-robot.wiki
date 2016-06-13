The task _libdoc_ generates keyword library documentation from sources of the following type:
* provided keyword libraries like _BuiltIn_
* keyword libraries implemented in Java
* keyword libraries implemented as resources
* keyword libraries implemented in Python

# Generating documentation for all provided libraries
By adding the following line to the gradle script, documentation for all provided libraries will be generated and stored under _build/libdoc_.

    libdoc.addAllProvided()
 
# Changing the output directory
By setting the task property _outputdir_ the directory where the generated documentation will be stored can be changed. The provided path can be relative to the project root.
The following will store the library documentation under _robot-indices_:

   libdoc.outputdir = 'robot-indices'

# Generating documentation for all Java based libraries found on classpath
The libdoc task can scan the classpath for Java based keyword libraries and generates documentation for all libraries found. This can be enabled by the following line:

    libdoc.addAllJavaLibsFromClasspath()

