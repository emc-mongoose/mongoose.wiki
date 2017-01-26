# High Level Use Cases

## 1. Configuration
### 1.1. Syntax
### 1.2. Aliasing
### 1.3. Pattern Values
## 2. Items
### 2.1. Generation*
#### 2.1.1. Random Item Ids
#### 2.1.2. Ascending Item Ids
#### 2.1.3. Descending Item Ids
#### 2.1.4. Items Id Prefix
#### 2.1.5. Items Id Radix
#### 2.1.6. Items Id Offset
#### 2.1.7. Items Id Length
#### 2.1.9. Data Items
##### 2.1.9.1. Fixed Size Data Items
###### 2.1.9.1.1. Empty Data Items
###### 2.1.9.1.2. Small Data Items (10KB)
###### 2.1.9.1.3. Default Data Items (1MB)
###### 2.1.9.1.4. Big Data Items (100MB)
###### 2.1.9.1.5. Very Big Data Items (10GB)
###### 2.1.9.1.6. Huge Data Items (1TB)
###### 2.1.9.1.7. Ultimate Data Items (100TB)
##### 2.1.9.2. Random Size Data Items
##### 2.1.9.3. Biased Random Size Data Items
#### 2.1.10. Path Items
#### 2.1.11. Token Items

2. **Input**
    1. CSV File
    2. Path Listing
3. **Output**
    1. Delay
    2. CSV File
    3. Destination Path
        1. Constant Destination Path
        2. Pattern Destination Path
        
## 3. Content

1. **Uniform Noise**
2. **External File**

## 4. Concurrency

1. **Default Concurrency Level (1)**
2. **Small Concurrency Level (10)**
3. **Medium Concurrency Level (100)**
4. **Big Concurrency Level (1K)**
5. **Very Big Concurrency Level (10K)**
6. **Huge Concurrency Level (100K)**
7. **Ultimate Concurrency Level (1M)**

## 5. Circularity

## 6. Load Jobs

1. **Naming**
2. **Limitation**
    1. Infinite by Default
    2. By Count
    3. By Rate
    4. By Transferred Data Size
    5. By Time
    6. By End of Items Input

## 8. Metrics

1. **Periodic Reporting**
2. **Suppress Reporting for the Precondition Jobs**
3. **Reporting Triggered by Load Threshold**
4. **I/O Traces Reporting**

## 9. Load Types

1. **Noop**
2. **Create**
   1. New Items
   2. Copy Mode
3. **Read**
   1. Disabled Validation
   2. Enabled Validation
   3. Partial
4. **Update**
    1. Overwrite
    2. Random Ranges Update
    3. Fixed Ranges Update
        1. Partial Overwrite
        2. Append
5. **Delete**

## 10. Scenarios

1. **Syntax**
2. **Default Scenario**
3. **Custom Scenario File**
4. **Job Configuration**
    1. Override Defaults
    2. Job Configuration Inheritance
    3. Reusing The Items
    4. Environment Values Substitution
5. **Job Types**
    1. Shell Command Job
        1. Blocking
        2. Non-blocking
    2. Load Job
    3. Precondition Load Job
    4. Parallel Job
    5. Sequential Job
    6. Loop Job
        1. Loop by Count
        2. Loop by Range
        3. Loop by Sequence
        4. Infinite Loop
    7. Mixed Job
        1. Separate Configuration
        2. Weighted Job
    8. Chain Job
        1. Separate Configuration
        2. Delay Between Operations

## 11. Socket

1. **Timeout**
2. **I/O Buffer Size Adjustment for Optimal Performance**

## 12. Storage Driver

1. **Distributed**
    1. Single Local Separate Storage Driver Service
    2. Two Local Separate Storage Driver Services (at different ports)
    3. Single Remote Storage Driver Services
    4. Two Remote Storage Driver Services
    5. Large Count of Remote Storage Driver Services
2. **Preparing the Storage**
    1. Auth Token
    2. Destination Path
4. **Filesystem Storage Driver**
5. **HTTP Storage Driver**
    1. SSL  
    2. Atmos
        1. Authentication
        2. Filesystem access
    3. S3
        1. Authentication
        2. Filesystem access
        3. Versioning
        4. Multipart Upload
    4. Swift
        1. Authentication
        2. Versioning
        3. Create Dynamic Large Objects
