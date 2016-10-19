# v2
1. Distributed Mode
2. Reporting:
    1. Item lists for reusing
    2. Statistics for the rates and timings
    3. High-resolution timings for each operation
3. Load Types:
    1. Create (with Copy Mode as an extension)
    2. Read
    3. Update
    4. Delete
4. Item Types:
    1. Containers (Bucket/Directory/etc)
    2. Data Items (Object/File/etc)
    3. Tokens (Subtenant/etc - to be implemented soon)
5. Cloud Storages Support:
    1. Amazon S3
    2. EMC Atmos
    3. OpenStack Swift
6. Filesystem Load Support
7. Content Modification/Verification Ability
8. Custom Content
9. Circular Load Mode
10. Scenario Scripting
11. Throttling
12. Web GUI
13. Dynamic Configuration Values
14. Custom Items Naming
15. SSL/TLS Support
16. Docker Integration

# v3
There are the features in addition to the v2's best features:

1. Weighted load support
2. User friendly CLI
3. Multi-part upload support for S3 and Swift
3. Non-blocking filesystem driver
4. HTTP storage driver is implemented using Netty and Epoll transport instead of Apache HTTP Core NIO used in v2