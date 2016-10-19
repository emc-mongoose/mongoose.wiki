# Environment Requirements 

* JRE 7+
* OS open files limit is at least a bit higher than specified concurrency level
* Few gigabytes of free memory. High-load tests may allocate up to 4-6 GB of the memory depending on the scenario.
* (Remote Storage) Connectivity with the endpoint nodes via the ports used
* (Distributed Mode) Connectivity with the load servers via port #1099

# Deployment

1. Download the latest Mongoose tar file
2. Copy the tar file to a proper directory and unpack the file: 
```bash
tar xvf mongoose-<VERSION>.tar
```

This command extracts the contents of the distribution into the directory ./mongoose-<VERSION> which will contain several directories and files. One of the files must be mongoose.jar. 

Note:
> In case of the distributed mode Mongoose should be also deployed to the load servers.
> Each of Mongoose load serivces should be started using the following command: 
> ```bash
java -jar mongoose-<VERSION>/mongoose.jar server

# Hello World

An user can try Mongoose without a real storage. Mongoose distribution contains a storage mock implementation for the demo/testing purposes.

Start the web storage mock first: 
```bash
java -jar <MONGOOSE_DIR>/mongoose.jar wsmock
```

Then open another console and start Mongoose itself: 
```bash
java -jar <MONGOOSE_DIR>/mongoose.jar
```

The line starts Mongoose with default scenario and the default configuration. By default Mongoose writes using Amazon S3 API to storage with IP address 127.0.0.1 (local host). Storage mock is already there to store the new objects.

Now you can switch between the two consoles to see how Mongoose regularly reports about objects created and the storage mock regularly reports about objects stored.

# Running

The following line contains a typical command that starts Mongoose run to create 100,000 data items of 8KB size: 
```bash
 java -Dstorage.addrs=10.64.84.<X>,10.64.84.<Y>,10.64.84.<Z> -Dload.limit.count=100000 -Ditem.data.size=8KB -Dauth.id=wuser1@SANITY.LOCAL -Dauth.secret=A5JKVKuSHp5Kme2qcMFlvMqEKbN+QBNF0tRuFleT -jar <MONGOOSE_DIR>/mongoose.jar
```

Where: 

* storage.addrs - the list of storage node IP addresses
* load.limit.count - the number of data items to create
* item.data.size - the size data items to create
* auth.id - "user" authentication identifier
* auth.secret - "user" authentication secret key

The command line above may look too long. The configuration parameters that change rarely can be stored in JAVA_TOOL_OPTIONS, which is a predefined environment variable used by Java.

Linux example: 
```bash
export JAVA_TOOL_OPTIONS="-Dstorage.addrs=10.64.84.<X>,10.64.84.<Y>,10.64.84.<Z> -Dload.limit.count=100000 -Ditem.data.size=8KB -Dauth.id=wuser1@SANITY.LOCAL -Dauth.secret=A5JKVKuSHp5Kme2qcMFlvMqEKbN+QBNF0tRuFleT" 
```

Windows example:
```bash
set JAVA_TOOL_OPTIONS=-Dstorage.addrs=10.64.84.<X>,10.64.84.<Y>,10.64.84.<Z> -Dload.limit.count=100000 -Ditem.data.size=8KB -Dauth.id=wuser1@SANITY.LOCAL -Dauth.secret=A5JKVKuSHp5Kme2qcMFlvMqEKbN+QBNF0tRuFleT 
```

Note:
> * If no configuration properties are set in the command line or by the environment variable, default configuration is used from <MONGOOSE_DIR>/conf directory.
> * If you're running against ECS, use its provision environment to obtain credentials and other information like bucket, subtenant, container, etc.
> * Please keep in mind that high load require a lot of system resources such as open file descriptors and Java heap memory. It may be necessary to specify the resource limits manually:
> ```bash
ulimit -n 1048576

# Results Analysis

## Standard Output

The expected console output looks like below: 
```bash
2016-06-24T07:08:39,506 I LogUtil              main                           Logging subsystem is ↩
   configured successfully
2016-06-24T07:08:39,612 I                      main                           Configuration paramet↩
   ers:
+--------------------------------+----------------------------------------------------------------+
| Key                            | Value                                                          |
+--------------------------------+----------------------------------------------------------------+
| item.type                      | data                                                           |
| load.type                      | create                                                         |
| load.threads                   | 1                                                              |
| load.limit.count               | 0                                                              |
| load.limit.time                | 0s                                                             |
| run.mode                       | standalone                                                     |
| run.version                    | 2.3.0                                                          |
| run.id                         | 2016.06.24.07.08.38.448                                        |
| storage.type                   | http                                                           |
+--------------------------------+----------------------------------------------------------------+
2016-06-24T07:08:39,614 I ScenarioRunner       main                           Using the scenario fr↩
   om the file "/home/kurila/work/mongoose/mongoose-2.3.0/scenario/default.json"
2016-06-24T07:08:39,850 I HttpBucketHelper     main                           Bucket "mongoose-2016↩
   .06.24.07.08.39.730" created
2016-06-24T07:08:39,895 I LoadExecutorBase     main                           0-S3-Create-1x1: will↩
   use "newDataItemSrc<BasicHttpData>" as an item source
2016-06-24T07:08:39,905 I LoadJob              main                           Start the job "0-S3-C↩
   reate-1x1"
2016-06-24T07:08:39,923 I LoadExecutorBase     0-S3-Create-1x1                count=(0/0); duration↩
   [us]=(0/0/0); latency[us]=(0/0/0); TP[op/s]=(0.000/0.000); BW[MB/s]=(0.000/0.000)
2016-06-24T07:08:49,942 I LoadExecutorBase     0-S3-Create-1x1                count=(1980/0); durat↩
   ion[us]=(4391/3901/48705); latency[us]=(1050/151/25281); TP[op/s]=(219.031/184.341); BW[MB/s]=(↩
   219.031/184.341)
2016-06-24T07:08:59,943 I LoadExecutorBase     0-S3-Create-1x1                count=(4391/0); durat↩
   ion[us]=(4226/3876/48705); latency[us]=(977/219/25281); TP[op/s]=(230.412/220.435); BW[MB/s]=(2↩
   30.412/220.435)
2016-06-24T07:09:09,944 I LoadExecutorBase     0-S3-Create-1x1                count=(6841/0); durat↩
   ion[us]=(4162/3870/48705); latency[us]=(907/154/25281); TP[op/s]=(235.291/235.836); BW[MB/s]=(2↩
   35.291/235.836)
2016-06-24T07:09:19,945 I LoadExecutorBase     0-S3-Create-1x1                count=(9344/0); durat↩
   ion[us]=(4112/3844/48705); latency[us]=(851/154/3537); TP[op/s]=(239.031/244.870); BW[MB/s]=(23↩
   9.031/244.870)
...
```

There is a table of some key configuration parameters in the beginning which are loaded from the default configuration file and overriden with CLI arguments:

* item.type: the default item type to use (container/data/token)
* load.type: the default load type to use (create/read/update/delete)
* load.threads: the default concurrency level to use
* load.limit.count: the default maximum count of the items to process (create/read/etc), 0 means no limit
* load.limit.time: the default load job time limit, 0 means no limit
* run.mode: the run mode (standalone/wsmock/server/client/webui)

After several initialization statements Mongoose starts reporting its progress every 10 seconds. Progress information is printed with the following layout: 

```
<TIMESTAMP> <LEVEL> <CLASS> <LOAD_JOB_NAME>↩
n=(<SUCCESS>/<FAIL>);↩
t[s]=(<JOB_TIME>/<DURATION_SUM>)↩
size=(<SIZE>);↩
TP[op/s]=(<AVG>/<AVG_LAST>);↩
BW[MB/s]=(<AVG>/<AVG_LAST>)↩
dur[us]=(<AVG>/<MIN>/<MAX>);↩
lat[us]=(<AVG>/<MIN>/<MAX>)
```

The summary metrics statement has a bit different metrics layout: 
```
n=(<SUCCESS>/<FAIL>);↩
t[s]=(<JOB_TIME>/<DURATION_SUM>)↩
size=(<SIZE>);↩
TP[op/s]=(<AVG>/<AVG_LAST>);↩
BW[MB/s]=(<AVG>/<AVG_LAST>)↩
dur[us]=(<AVG>/<MIN>/<LOQ>/<MED>/<HIQ>/<MAX>);↩
lat[us]=(<AVG>/<MIN>/<LOQ>/<MED>/<HIQ>/<MAX>)
```



count=(<SUCCESS>/<FAIL>);↩
duration[us]=(<AVG>/<MIN>/<LOQ>/<MED>/<HIQ>/<MAX>);↩
latency[us]=(<AVG>/<MIN>/<LOQ>/<MED>/<HIQ>/<MAX>);↩
TP[op/s]=(<AVG>/<AVG_LAST>);↩
BW[MB/s]=(<AVG>/<AVG_LAST>)
						

	

n=(<SUCCESS>/<FAIL>);↩
t[s]=(<JOB_TIME>/<DURATION_SUM>)↩
size=(<SIZE>);↩
TP[op/s]=(<AVG>/<AVG_LAST>);↩
BW[MB/s]=(<AVG>/<AVG_LAST>)↩
dur[us]=(<AVG>/<MIN>/<LOQ>/<MED>/<HIQ>/<MAX>);↩
lat[us]=(<AVG>/<MIN>/<LOQ>/<MED>/<HIQ>/<MAX>)
						
Where "LOQ" is a low quartile of the distribution and "HIQ" is a high quartile.

# Log Files

The tool saves rich logging information about the events and performance metrics. The particular path for the logs for every run may be determined as log/**RUN_ID**. The directory contains a subset of the following files:

* 3rdparty.log

   Third party libraries logging goes here

* config.log (available since v1.0.0)

    Effective run configuration. In case a run was restarted or resumed several times, the log file contains several configurations

* errors.log

    The file contains error and warning messages

* items.csv

    The file contains information about processed data items with the entries pattern:

    ```
    <ITEM_PATH>,<ITEM_RING_OFFSET>,<ITEM_SIZE>,<RING_LAYER_#>/<UPDATED_RANGES_MASK>
    ```

    This file is without a header line because some users shuffle it.

* messages.log
    
    The file contains Mongoose internal log messages.

* perf.avg.csv (optional, created by Mongoose ≥ 0.8)

    The file contains periodic performance metrics dumps. The header line describes the content:

    * DateTimeISO8601,
    * LoadId,
    * TypeAPI,
    * TypeLoad,
    * CountConn,
    * CountNode,
    * CountLoadServer,
    * CountSucc,
    * CountFail,
    * Size,
    * JobDuration[s],
    * DurationSum[s],
    * TPLast[op/s],
    * TPAvg[op/s],
    * BWAvg[MB/s],
    * BWLast[MB/s],
    * DurationAvg[us],
    * DurationMin[us],
    * DurationMax[us],
    * LatencyAvg[us],
    * LatencyMin[us],
    * LatencyMax[us]

* perf.sum.csv

    The file contains summary performance information calculated at the end of the run. The header line describes the content:

    * DateTimeISO8601,
    * LoadId,
    * TypeAPI,
    * TypeLoad,
    * CountConn,
    * CountNode,
    * CountLoadServer,
    * CountSucc,
    * CountFail,
    * Size,
    * JobDuration[s],
    * DurationSum[s],
    * TPAvg[op/s],
    * TPLast[op/s],
    * BWAvg[MB/s],
    * BWLast[MB/s],
    * DurationAvg[us],
    * DurationMin[us],
    * DurationLoQ[us],
    * DurationMed[us],
    * DurationHiQ[us],
    * DurationMax[us],
    * LatencyAvg[us],
    * LatencyMin[us],
    * LatencyLoQ[us],
    * LatencyMed[us],
    * LatencyHiQ[us],
    * LatencyMax[us] 

* perf.trace.csv

    The file contains detailed performance metrics per data item processed. The entry pattern is described by header:

    * Thread,
    * TargetNode,
    * ItemId,
    * ItemSize,
    * StatusCode,
    * ReqTimeStart[us],
    * RespLatency[us],
    * DataLatency[us],
    * Duration[us] 

    The result code in the perf.trace.csv file may have one of the values below 

| Code | Description                       | HTTP response codes                    |
| ---- | --------------------------------- | -------------------------------------- |
| 0    | Success                           | 2xx                                    |
| 1    | Cancelled                         |                                        |
| 2    | Unknown failure                   | all other codes                        |
| 3    | I/O failure                       |                                        |
| 4    | Timeout                           | 504                                    |
| 5    | Unrecognized storage response     |                                        |
| 6    | Client failure or invalid request | 100, 400, 405, 409, 411, 414, 416      |
| 7    | Internal storage failure          | 413, 415, 429, 500, 501, 502, 503, 505 |
| 8    | Item not found on the storage     | 404                                    |
| 9    | Authentication/access failure     | 401, 403                               |
| 10   | Data item corrupted               |                                        |
| 11   | Not enough space on the storage   | 507                                    |

# Docker

## Get an image

To get the latest stable version:

```bash
docker pull akurilov/mongoose
```

Otherwise, get the specific version:

```bash
docker pull akurilov/mongoose:2.5.3
```

## Run the load server

```bash
docker run -d --name mongoose-server akurilov/mongoose server
```

## Run the load client

```bash
 docker run -d --name mongoose-client --env 'JAVA_TOOL_OPTIONS=-Dstorage.addrs=10.249.249.235,10.249.249.236,10.249.249.237,10.249.249.238 -Dload.servers=10.249.248.235,10.249.248.236,10.249.248.237,10.249.248.238 -Dload.threads=40 -Ditem.data.size=10KB -Dauth.id=wuser1@sanity.local -Dauth.secret=r+prABmbCjMQLvRh4JwHE9Ua2j4ktwKT49dZeVp4 -Drun.mode=client' akurilov/mongoose
```

## Looking into the logs

```bash
docker logs --tail 100 -f mongoose-client
```

## Use with high-level CLI

```bash
docker run --rm akurilov/mongoose --ip 10.77.33.110 --user wuser1@sanity.local --secret g9yWv/uuso+YpPYRYmB2mwwBbyftmE1Rn2IRWZf+ --write --count 10000 
```

# Web GUI

1. Start Mongoose in WebUI mode: 

    ```bash
    java -jar <path_to_jar>/mongoose.jar webui 
    ```

2. Open a browser and go to the address <current_machine_IP>:8080. For instance, http://localhost:8080/

