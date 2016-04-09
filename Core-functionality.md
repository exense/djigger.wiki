As a first step toward documenting djigger's functionality, we set up a feature page available on [denkbar.io] : (http://denkbar.io/tooling/djigger/) and we are now working on improving this section.

# Aggregation

## The logic behind thread stack aggregation

Our sampler is based on the idea of grouping stacktraces that have identical paths, and then splitting the tree when the leaves diverge. Therefore, next to each node in the trees, you'll see a stacktrace count in the tree (between brackets : [20]) and a percentage (for instance "7%") : 

`io.djigger.collector.test.BasicJMXJVM.main  7%   [20]`

The percentage is calculated based on top level node (root of the tree).

## Why does it work

This allows you to group not only stacktraces coming from the same thread or transaction _over time_, but also stacktraces coming from different threads doing the same thing (and which are likely having the same problem). This is a very powerful feature.

Of course the thread timeline allows for filtering as well and will let you identify stacktraces coming from a specific thread in a specific time window (see the section "Thread Timeline").

# Filtering functionality

## Stacktrace filter

The stacktrace filter will modify the tree based on your query in order to filter it and reduce it so as to only see the branches you're interested in. That allows you to filter out the noise of all of the threads that do nothing in the JVM or that do things you're not currently interested in. Let's say you're only interested in the stacktrace that have something to do with the io.djigger packages, just type the following text in and hit RETURN :

``` io.djigger ```

## Node filter

The node filter is designed as clarity and analytic filter. It allows you to filter out _packages_ in the branches of your tree. For instance, when you see a bunch of chained filters or multiple invocation calls that hinder to readability of your stack, you can simply filter them out by using the "not operator".

``` NOT (sun OR invoke)```


## List of supported operators

At this point :

* `AND`
* `OR`
* `NOT`
* `( )`

Regex support is in our plans.

# Visualization

## Tree View & Reverse Tree View

[placeholder]

## Block view & Reverse Block View

[placeholder]

## Thread timeline

[placeholder]
