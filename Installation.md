# Installation



Here's what you need to do after downloading a release archive or building the jars.

If you're only interested in sampling via direct JMX connection, thread dump parsing or process attach and do not wish to set up a 24/7 monitoring collector or use instrumentation, skip directly to the last section ( "Any other mode, directly using the client" ).

_Collector mode_ : 

Requirements :  local mongoDB binaries (mongod daemon, preferably 3.0+), open JMX ports on the monitored JVM, java 6+ JRE or JDK (JDK needed for process attach)

* if the binaries aren't accessible via your system PATH variable, set your java and mongoDB paths (location of the mongoDB binaries) in the startCollector.bat or .sh file of the djigger/collector/bin folder (depending whether you're running the collector on a windows or unix platform)
* configure your collectorConf file so as to set the retention policy (TTL) you want, in seconds and configure your db host
* configure your JMX connections (either via XML format or simple flat CSV lines, as showcased in the example file), in the djigger/collector/conf folder (you can set as many key-values as you want to tag your thread dumps and query them later on via the store functionality in the client)
    - If XML : the attributes are listed as nested entries, just open the example given in the Collector.xml file, and you should be able to configure your JMX connection easily
    - If CSV : all you need is to set a few attributes on each line, representing a different connection. The columns work as follows : `hostname;jmx_port_number;jmx_user;path_to_file_containing_jmx_password;sampling_rate;attribute_key_1;attribute_value_1;attribute_key_n;attribute_value_n;`
* make sure that your target JVM's are JMX enabled. You need the following command line flags to be set : 
```
-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port={your_jmx_port} 
-Dcom.sun.management.jmxremote.authenticate=false 
-Dcom.sun.management.jmxremote.ssl=false
```
* start your mongoDB instance and then start the collector (startCollector script in the /bin folder)

You should now see documents being inserted in the threaddump collection of your mongoDB instance JVM, which means that the target JVM is being monitored. You can now go to the client section down below and start analyzing your data!

_Agent mode_ :
* just set the following command line flags on the target jvms and make the jar files available on the underlying host :
```
-javaagent:{path_to_the_djigger_agent_folder_here}\djigger\agent\lib\java-agent-{build_number_here}-SNAPSHOT.jar=port:{your_agent_port_here}
```

Then see client side configuration at the bottom of this page.

_Process attach_ :

* all you need to do is to add the tools.jar file from the corresponding JDK (needs to be the same version as the target JVM) to the client's classpath.

Then see client side configuration at the bottom of this page.

_Any other mode, directly using the client_ :

The only requirement is access to a JRE (or JDK for process attach, because the tools.jar needs to be on the classpath, and the same jdk version as the target JVM has to be used).

* set your java path in the startClient script of the djigger/client/bin folder
* connect to the target JVM(s) via the plugin of your choice (JMX, process attach, agent or Store, if you set up a collector) or parse an aggregate of thread dumps from a jstack output file (or by sending multiple SIGQUIT signals to the JVM, using kill -3 PID on UNIX, and Ctrl+Break on Windows)
* start analyzing your trees of thread dumps with the various filtering, aggregation and visualization functions of djigger! More documentation and case studies coming soon on how to best take advantage of djigger's functionalities!