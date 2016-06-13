The task _libdoc_ generates keyword library documentation from sources of the following type:
* provided keyword libraries like _BuiltIn_
* keyword libraries implemented in Java
* keyword libraries implemented as resources
* keyword libraries implemented in Python

# Generating documentation for all provided libraries
By adding the following line to the gradle script, documentation for all provided libraries will be generated and stored under _build/libdoc_.

    libdoc.addAllProvided()
 