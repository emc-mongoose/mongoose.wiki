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

    Mongoose has rich configuration subsystem.  

2. **[[Items|v3.2 User Guide#2-items]]**

    Item is the unit of the load progress and metrics accounting. An item may be a file,
    cloud storage data object, some kind of token or something else.   

3. **[[Content|v3.2 User Guide#3-content]]**

    

4. **[[Concurrency|v3.2 User Guide#4-concurrency]]**



5. **[[Circularity|v3.2 User Guide#5-circularity]]**



6. **[[Load Jobs|v3.2 User Guide#6-load-jobs]]**



7. **[[Metrics Reporting|v3.2 User Guide#7-metrics-reporting]]**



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

