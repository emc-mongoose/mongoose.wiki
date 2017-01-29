# Use Case Implementation Lifecycle

1. Requested
2. Requirements Available
2. Specification Available
3. Estimated
4. Scheduled
5. Under Development
6. Tested Manually
7. Usage Documentation Available
8. Released
9. Covered With Automated Tests
10. Enhanced

# Use Cases

## 1. Configuration
### 1.1. Syntax
### 1.2. CLI Arguments Aliasing
### 1.3. Pattern Values

## 2. Items
### 2.1. Types
#### 2.1.1. Data Items
##### 2.1.1.1. Fixed Size Data Items
###### 2.1.1.1.1. Empty Data Items
###### 2.1.1.1.2. Small Data Items (10KB)
###### 2.1.1.1.3. Default Data Items (1MB)
###### 2.1.1.1.4. Big Data Items (100MB)
###### 2.1.1.1.5. Very Big Data Items (10GB)
###### 2.1.1.1.6. Huge Data Items (1TB)
###### 2.1.1.1.7. Ultimate Data Items (100TB)
##### 2.1.1.2. Random Size Data Items
##### 2.1.1.3. Biased Random Size Data Items
#### 2.1.2. Path Items
#### 2.1.3. Token Items
### 2.2. Input
#### 2.2.1. CSV File
#### 2.2.2. Path Listing
#### 2.2.3. New Items Input
#### 2.2.3.1. Random Item Ids
#### 2.2.3.2. Ascending Item Ids
#### 2.2.3.3. Descending Item Ids
#### 2.2.3.4. Items Id Prefix
#### 2.2.3.5. Items Id Radix
#### 2.2.3.6. Items Id Offset
#### 2.2.3.7. Items Id Length
### 2.3. Output
#### 2.3.1. Delay
#### 2.3.2. CSV File
#### 2.3.3. Destination Path
##### 2.3.3.1. Constant Destination Path
##### 2.3.3.2. Pattern Destination Path  

## 3. Content
### 3.1. Uniform Noise
### 3.2. External File

## 4. Concurrency
### 4.1. Default Concurrency Level (1)
### 4.2. Small Concurrency Level (10)
### 4.3. Medium Concurrency Level (100)
### 4.4. Big Concurrency Level (1K)
### 4.5. Very Big Concurrency Level (10K)
### 4.6. Huge Concurrency Level (100K)
### 4.7. Ultimate Concurrency Level (1M)

## 5. Circularity

## 6. Load Jobs
### 6.1. Naming
### 6.2. Limitation
#### 6.2.1. Infinite by Default
#### 6.2.2. By Count
#### 6.2.3. By Rate
#### 6.2.4. By Transferred Data Size
#### 6.2.5. By Time
#### 6.2.6. By End of Items Input

## 8. Metrics
### 8.1. Periodic Reporting
### 8.2. Suppress Reporting for the Precondition Jobs
### 8.3. Reporting Triggered by Load Threshold
### 8.4. I/O Traces Reporting

## 9. Load Types

### 9.1. Noop
### 9.2. Create
#### 9.2.1. New Items
#### 9.2.2. Copy Mode
### 9.3. Read
#### 9.3.1. Disabled Validation
#### 9.3.2. Enabled Validation
#### 9.3.3. Partial
### 9.4. Update
#### 9.4.1. Overwrite
#### 9.4.2. Random Ranges Update
#### 9.4.3. Fixed Ranges Update
##### 9.4.3.1. Partial Overwrite
##### 9.4.3.2. Append
### 9.5. Delete

## 10. Scenarios

### 10.1. Syntax
### 10.2. Default Scenario
### 10.3. Custom Scenario File
### 10.4. Job Configuration
#### 10.4.1. Override Defaults
#### 10.4.2. Job Configuration Inheritance
#### 10.4.3. Reusing The Items
#### 10.4.4. Environment Values Substitution
### 10.5. Job Types
#### 10.5.1. Shell Command Job
##### 10.5.1.1. Blocking
##### 10.5.1.2. Non-blocking
#### 10.5.2. Load Job
#### 10.5.3. Precondition Load Job
#### 10.5.4. Parallel Job
#### 10.5.5. Sequential Job
#### 10.5.6. Loop Job
##### 10.5.6.1. Loop by Count
##### 10.5.6.2. Loop by Range
##### 10.5.6.3. Loop by Sequence
##### 10.5.6.4. Infinite Loop
#### 10.5.7. Mixed Job
##### 10.5.7.1. Separate Configuration
##### 10.5.7.2. Weighted Job
#### 10.5.8. Chain Job
##### 10.5.8.1. Separate Configuration
##### 10.5.8.1.2. Delay Between Operations

## 11. Socket
### 11.1. Timeout
### 11.2. I/O Buffer Size Adjustment for Optimal Performance

## 12. Storage Driver
### 12.1. Distributed
#### 12.1.1. Single Local Separate Storage Driver Service
#### 12.1.2. Two Local Separate Storage Driver Services (at different ports)
#### 12.1.3. Single Remote Storage Driver Services
#### 12.1.4. Two Remote Storage Driver Services
#### 12.1.5. Large Count of Remote Storage Driver Services
### 12.2. Preparing the Storage
#### 12.2.1. Auth Token
#### 12.2.2. Destination Path
### 12.3. Filesystem Storage Driver
### 12.4. HTTP Storage Driver
#### 12.4.1. SSL  
#### 12.4.2. Atmos
##### 12.4.2.1. Authentication
##### 12.4.2.2. Filesystem access
#### 12.4.3. S3
##### 12.4.3.1. Authentication
##### 12.4.3.2. Filesystem access
##### 12.4.3.3. Versioning
##### 12.4.3.4. Multipart Upload
#### 12.4.4. Swift
##### 12.4.4.1. Authentication
##### 12.4.4.2. Versioning
##### 12.4.4.3. Create Dynamic Large Objects
