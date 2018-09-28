##gradle编译问题
在使用gradlew tasks查看构建任务的时候遇到一个错误是这样的：

`Starting a Gradle Daemon, 1 incompatible and 3 stopped Daemons could not be reused, use --status for details

FAILURE: Build failed with an exception.

* What went wrong:
Unable to start the daemon process.
This problem might be caused by incorrect configuration of the daemon.
For example, an unrecognized jvm option is used.
Please refer to the user guide chapter on the daemon at https://docs.gradle.org/4.1/userguide/gradle_daemon.html
Please read the following process output to find out more:
-----------------------
Error occurred during initialization of VM
Could not reserve enough space for 1572864KB object heap
`
主要的问题是由于JVM使用内存不足导致的，需要到gradle.properties中修改成org.gradle.jvmargs=-Xmx512m即可