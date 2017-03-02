# Mongoose

## Description
Mongoose is a high-load storage performance testing automation tool.

The Mongoose Load Engine is capable to work with:

* A million of concurrent connections
* A million of operations per second
* A million of items which may be processed multiple times in the circular load mode
* A million of items which may be stored in the storage mock

Basically, Mongoose may be started very simply:
```bash
java -jar mongoose.jar
```

## Features

### Core Functionality

1. **[[Configuration|v3.2 User Guide#1-configuration]]**

    Mongoose has rich configuration subsystem. It supports mapping to provide a backward
    compatibility and the 
    [[values generated using the pattern|v3.2 User Guide#13-configuration-pattern-values]].

2. **[[Items|v3.2 User Guide#2-items]]**

    Item is the unit of the load progress and metrics accounting. An item may be a file,
    cloud storage data object, some kind of token or something else. The
    [[*data* items|v3.2 User Guide#211-data-items]] describe the data to use to perform a load 
    operation (some fixed or random size, content source, etc).
    
    Mongoose may persist the items used in a run/job info to a specified
    [[output|v3.2 User Guide#23-items-output]] which later may be used as 
    [[items input|v3.2 User Guide#22-items-input]] for another run/job.

3. **[[Content|v3.2 User Guide#3-content]]**

    Different data may be used to perform a load on a storage. By default Mongoose uses random,
    uncompressible data. An user may supply
    [[custom data source|v3.2 User Guide#32-payload-from-the-external file]] instead. 

4. **[[Concurrency|v3.2 User Guide#4-concurrency]]**

    In contradiction to all other comparable performance testing software, Mongoose doesn't use the 
    threads to set up a specified concurrency level. This allows to use very high concurrency (up to
    **1 million** of simultaneous connections/open files) easily.

5. **[[Circularity|v3.2 User Guide#5-circularity]]**

    The so called *circularity* feature allows to use the limited amount of *items* for an unlimited 
    test run/load job by reusing these items again and again (circularly).

6. **[[Load Jobs|v3.2 User Guide#6-load-jobs]]**

    A *load job* is an unit of a test run with its own configuration and metrics reporting. An 
    user may consider a load job as a test step.

7. **[[Metrics Reporting|v3.2 User Guide#7-metrics-reporting]]**

    The metrics reported by Mongoose are designed to be most useful for performance analysis.
    The following metrics are accounted:
    * Counts: items, bytes, elapsed and effective times.
    * Rates: items per second and bytes per second.
    * Timing distributions for operation durations and network latencies.
    
    There are the metrics outputs performed periodically while a load job is running and
    total ones when a load job is finished.
    
    Also, it's possible to
    [[obtain the highest-precision metrics (for each operation)|v3.2-User-Guide#74-io-traces-reporting]].  

8. **[[Load Types|v3.2 User Guide#8-load-types]]**



9. **[[Scenarios|v3.2 User Guide#9-scenarios]]**



10. **[[Storage Driver|v3.2 User Guide#10-storage-driver]]**

    Mongoose supports different storage types: a filesystem or a cloud storage. Currently, the 
    following cloud storage APIs are supported: Amazon S3, EMC Atmos and OpenStack Swift. 

### Other

## Further Reading

*[[Mongoose v3.2.0|v3.2/Overview]]*

**[[Mongoose v3.1.0|v3.1/Overview]]**

[[Mongoose v3.0.5|v3.0/Overview]]

[Mongoose v2.x.x](http://emc-mongoose.github.io/mongoose)

[[Mongoose v1.x.x|v1.x/Overview]]

