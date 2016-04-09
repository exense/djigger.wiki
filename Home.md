# Welcome to the djigger wiki!

These pages are still under construction and content is being added, corrected and refined on a daily basis, so please check out the wiki again in a few days if the information you're looking for is missing or provide us with direct feedback using the communication means listed on our contact page at http://denkbar.io/contact/ .

# A short introduction to djigger.

Thank you for your interest in our software. Here's a short introduction to digger.


<p>

<p align="center">
<img src ="http://denkbar.io/media/filer_public/e5/d6/e5d68412-69f2-4646-8eed-5477c86eec06/djigger_simple.png" />
</p>

djigger is a production-ready performance analysis and monitoring solution for java applications which relies primarily on an advanced round-the-clock sampler and an agent mode for instrumentation. The client contains all the means necessary to connect to a target JVM (standard JMX connection capability, process attach, etc) or to analyze it's behaviour offline or post-mortem (via djigger's saved sessions, persistence store or jstack output parser). Store mode is a direct connection to the mongoDB instance used to persist the samples taken by our headless collector. TTL functionality at the threaddump collection level allows the user to monitor his java apps 24/7 without having to worry about running out of space. Scalability and performance is managed by the native capabilities of the underlying mongoDB-backed Persistence Store (via setting secondary indexes on custom attributes and using mongoDB's scalable collections).

# Why another profiler and APM?

While we find some of the newer open source projects highly interesting, we felt we needed to release djigger publicly. We believe there is simply no other sampler that comes close to bringing the same level of quality and functionality and also that there isn't much more missing to be able to turn the tool into a full-featured APM.

Also djigger is the result of years of iterations analyzing the performance of hundreds of applications and pouring that experience right back into the tool in the form of custom-tailored functions. So whether you want to use it, fork our code or contribute to our project, we're simply happy to share our experience and give people an opportunity to benefit from it. We believe that's what open source is about.