### Contents
 - [What log level should you use when running emane?](#What log level should you use when running emane)
 - [Does EMANE require virtualization?](#Does EMANE require virtualization)
 - [What operating systems does EMANE run on?](#What operating systems does EMANE run on)

###<a name='What log level should you use when running emane'></a> What log level should you use when running emane?
Log output can have a significant impact on the fidelity of your emulation. It is recommended that you run all of the emane family of applications using log level 3. This will result in the output of all log messages *INFO* level and lower which will show you the current running configuration as well as any detected errors.

###<a name='Does EMANE require virtualization'></a> Does EMANE require virtualization?
EMANE does not require virtualization but that is not the right question to ask. EMANE can safely be thought of as being composed of two major subsystems. The first subsystem handles network emulation and the second handles routing traffic to and from the emulator. We refer to the second subsystem as the *transport* or *application/emulation boundary*. If you are using the [[Virtual Transport]] you need to provide network stack isolation for each NEM in your EMANE deployment. There are a number of ways to achieve this: use multiple physical computers, use virtualization or use LXC containers. So the proper question to ask yourself is *how are you going to achieve network stack isolation?*

###<a name='What operating systems does EMANE run on'></a> What operating systems does EMANE run on?
EMANE runs on Linux. The version of EMANE that this fork was based on had cross platform support using the [ACE](http://www.cs.wustl.edu/~schmidt/ACE.html) framework. Emulation fidelity was poor on MS Windows and there was virtually no user base to justify the testing and maintenance. As we started refactoring APIs to take advantage of C++11 language features, the decision was made to migrate towards a native code base. EMANE 0.9.1 represents a step towards that goal.