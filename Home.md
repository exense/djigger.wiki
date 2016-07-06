# Release notes of version 1.5.1

Here's a non-exhaustive list of what's changed in 1.5.1 :

* Collector config

    * Collector configuration now only requires one command line flag ("collectorConfig"), the connection file pointers are now defined as a list of paths inside the collector's config file.
    * You can now define as many connection files as you wish.
    * You can now point at a folder or multiple folders, which will be browsed reccursively and searched for xml and csv file extensions, allowing you to dispatch and organize your config giles as you wish

* Client views and functionality
    * A new toggle has been added for estimating call counts in the tree views
    * A thread name filter has been added
    * Views for listing instrumentation events and dynamic subscriptions have been added
    * A Sequence Tree view for visualizing transactions has been added
    * Drill down functionality (right click menu entry) has been added for navigating distributed transactions (assuming you're using agent subscriptions)
    * Bugfixed the time picker in Store mode so that the 5 minute interval (for example) is always refreshed upon click

* Agent subscriptions
    * We've introduced a subscription mechanism which allows you to apply tracers on any given JVM
    * The default subscriptions we've added are Http client and Servlet tracers, which feature correlation id injection for distributed transaction tracing, and also a SQL tracer for analysis of query duration based on the text of the query
    * You can extend the subscription mechanism via our API, using javaassist semantics
    * The API and agent subscription functionality hasn't been documented yet (it will be soon), but you can already take a look at our sample connection config files if you wish to use them

* Mac / OSX support
    * The following bug fixes have been applied :
        * Can't pick a file name at session export time when using the system specific file chooser (aqua LookAndFeel)
        * Right key and left key events don't open and close children in the tree views
    * Start scripts (.command file extensions in the bin folder) for Max OS have been added


# Welcome to the djigger wiki!

We hope you'll enjoy browsing our documentation. More content is added on a daily basis, but if you have any question, please use the communication means listed on our contact page at http://denkbar.io/contact/ . We'll be happy to answer them.

<p align="center">
<img src ="http://denkbar.io/media/filer_public/e5/d6/e5d68412-69f2-4646-8eed-5477c86eec06/djigger_simple.png" />
</p>

# A short introduction to djigger.

djigger is a production-ready performance analysis and monitoring solution for java applications which relies primarily on an advanced round-the-clock sampler and an agent mode for instrumentation. The client contains all the means necessary to connect to a target JVM (standard JMX connection capability, process attach, etc) or to analyze it's behaviour offline or post-mortem (via djigger's saved sessions, persistence store or jstack output parser). Store mode is a direct connection to the mongoDB instance used to persist the samples taken by our headless collector. TTL functionality at the threaddump collection level allows the user to monitor his java apps 24/7 without having to worry about running out of space. Scalability and performance is managed by the native capabilities of the underlying mongoDB-backed Persistence Store (via setting secondary indexes on custom attributes and using mongoDB's scalable collections).

# Technical architecture overview (APM mode)

Please note that almost all functionality is also accessible in the "standalone" mode, meaning that you only have to start the client. The client then connects directly to the target JVMs and you don't have to install a collector nor mongoDB.

![technical overview](http://denkbar.io/media/filer_public/36/cb/36cbec01-c63d-4c70-8d79-16e24291a2be/architecture.png)

# Why another profiler and APM?

While we find some of the newer open source projects highly interesting, we felt we needed to release djigger publicly. We believe there is simply no other sampler that comes close to bringing the same level of quality and functionality and also that there isn't much more missing to be able to turn the tool into a full-featured APM.

Also djigger is the result of years of iterations analyzing the performance of hundreds of applications and pouring that experience right back into the tool in the form of custom-tailored functionality. So whether you want to use it, fork our code or contribute to our project, we're simply happy to share our experience and give people an opportunity to benefit from it. We believe that's what open source is about.