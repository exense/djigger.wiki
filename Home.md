# Description

djigger is a full-featured performance analysis and monitoring solution for java applications which relies primarily on an advanced round-the-clock sampler and an agent mode for instrumentation. The client contains all the means necessary to connect to a target JVM and offers Store & JMX connection capability, process attach, a jstack output parser, and the means to connect to a djigger agent. Store mode is a direct connection to the mongoDB instance used to persist the samples taken by the headless jetty collector. TTL functionality at the threaddump collection level allows the user to monitor his java apps 24/7 without having to worry about running out of space.

# Installation

Requirements : a running mongoDB instance (preferably 3.0+), and open JMX ports on the monitored JVM, java 6+

Here's what you need to do after downloading a release archive or building the jars.

_Collector mode_ : 
* set your java and mongoDB paths (location of the mongoDB binaries) in the startCollector.bat or .sh file of the djigger/collector/bin folder (depending whether you're running the collector on a windows or unix platform)
* configure your collectorConf file so as to set the retention policy (TTL) you want, in seconds and configure your db host
* configure your JMX connections (either via XML format or simple flat CSV lines, as showcased in the example file), in the djigger/collector/conf folder (you can set as many key-values as you want to tag your thread dumps and query them later on via the store functionality in the client)
* make sure that your target JVM's are JMX enabled. You need the following command line flags to be set : 
``-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port={your_jmx_remote_port_here} -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false``
* start your mongoDB instance and then start the collector (startCollector script in the /bin folder)

You should now see documents being inserted in the threaddump collection of your mongoDB instance JVM, which means that the target JVM is being monitored. You can now go to the client section down below and start analyzing your data!

_Agent mode_ :
* just set the following command line flags on the target jvms and make the jar files available on the underlying hos :
**-javaagent:{path_to_the_djigger_agent_folder_here}\djigger\agent\lib\java-agent-{build_number_here}-SNAPSHOT.jar=port:{your_agent_port_here}**. Then see client side configuration below.

_Any other mode, directly using the client_ :
* set your java path in the startClient script of the djigger/client/bin folder
* connect to the target JVM(s) via the plugin of your choice (JMX, process attach, agent) or parse an aggregate of thread dumps from a jstack file (kill -3 PID)
* start analyzing your trees of thread dumps with the various filtering, aggregation and visualization functions of djigger! More documentation and case studies coming soon on how to best take advantage of djigger's functionalities!