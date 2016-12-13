# Introduction

When Mongoose load job starts there's some short delay before the warmup is done and all channels are busy with I/O tasks. It's expected that the performance rates are lower during this warmup time range. Moreover, at the load job end some channels may remain busy with the I/O task while other threads/connections are finished already.

# Requirements

1. Measure the performance rates only while the busy channels count is higher than the configured threshold value.

# Limitations

TODO

# Approach

## Configuration

The full load threshold which value may be from 0 to 1 (inclusive). The configuration parameter is
```
load-metrics-threshold
```

## Design

* Let the configured threshold be ***P***.
* Let configured concurrency level be ***C*** and current busy connections/threads count be ***N***. 

### Local Mode Steps

1. Wait while not N > C * P
2. Create separate metrics instance and start the metrics gathering
3. Wait while not N < C * P
4. Stop the separate metrics gathering
5. Output the summary for the separate metrics

### Distributed Mode Steps

1. Wait until all the load servers are in the "full throttle" state
2. Create separate metrics instance and start the distributed metrics gathering
3. Wait until all any load server exits the "full throttle" state
4. Stop the separate metrics gathering
5. Output the summary for the separate metrics

# Reporting

## Standard Output

TODO

## Log Files

TODO