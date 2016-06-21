1. Distributed Mode
2. Reporting:
  1. Item lists for reusing
  2. Statistics for the rates and timings
  3. High-resolution timings for each operation
3. Supported Load Types:
  1. Write (Update/Append are implemented as partial cases of Write)
  2. Read (Partial case is to be implemented soon)
  3. Delete
4. Abstract Load Engine supports different item types:
  1. Containers (Bucket/Directory/etc)
  2. Data Items (Object/File/etc)
  3. Tokens (Subtenant/etc - to be implemented soon)
5. Cloud storage support:
  1. Amazon S3
  2. EMC Atmos
  3. OpenStack Swift
6. Filesystem Operations Support
7. Custom Content Generation
8. Content Updating and Verification Ability
9. Circular Load Mode
10. Scenario Scripting
11. Throttling
12. Web GUI
13. Dynamic Configuration Parameters
14. Customizable Items Naming
15. SSL/TLS Support (since v2.1.0)
16. Docker Integration