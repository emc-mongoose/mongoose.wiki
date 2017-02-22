# Major Improvements

* [[New Architecture|v3.0/Architecture]]

* [[Non-blocking filesystem storage driver|v3.0/NIO Storage Driver]]

* Netty-based storage driver for the HTTP

  Using Netty instead of Apache's HTTP core NIO library is expected to
  improve the performance
  
* [[User-friendly CLI|v3.0.0-CLI.md]]

# New Features

* [[Multi-Part Upload|v3.0/Multi Part Upload]]
* [[Mixed/Weighted Load Support|v3.0/Mixed and Weighted Load]]
* [[Fixed Byte Ranges Update|v3.0/Fixed Byte Ranges Update]]

# Essential Differences from 2.x.x

* Configured concurrent connection count (in the case of a non-FS storage driver) is shared between all the configured storage nodes. So if it's configured concurrency level of N1 and the count of the storage nodes is N2 then the total concurrent connection count is still N1 (before 3.0.0 it was N1 x N2).
* I/O trace logging is disabled by default by performance considerations. An user should manually modify the logging configuration file to enable the I/O trace logging.
* Processed items logging is disabled by default by performance considerations. An user should manually specify the item output file if needed.
* Content verification on read is disabled by default by performance considerations.

# Other Notable Changes

* Faster 64-bit data verification instead of old byte-by-byte approach.
* Epoll I/O mechanism is used if available.
* Configurable I/O traces fields output.
* New "NOOP" load type support useful to perform the dry runs.

# Documentation

1. [[Usage|v3.0/Usage]]
2. [[How To|v3.0/How To]]
3. [[Configuration|v3.0/Configuration]]
4. [[Troubleshooting|v3.0/Troubleshooting]]
5. Design
    1. [[Architecture|v3.0/Architecture]]
    2. [[Components|v3.0/Components]]
    3. [[Dependencies||v3.0/Dependencies]]
    4. [[CLI|v3.0/CLI]]
    5. [[Configuration|v3.0/Configuration]]
    6. [[Output|v3.0/Output]]
    7. [[NIO Storage Driver|v3.0/NIO Storage Driver]]
    8. [[Copy Mode|v3.0/Copy Mode]]
    9. [[I/O Path|v3.0/IO Path]]
    10. [[Multipart Upload|v3.0/Multi Part Upload]]
    11. [[Fixed Byte Ranges Update|v3.0/Fixed Byte Ranges Update]]
    
