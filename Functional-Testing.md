# Contents

1. **[Configuration](#1-configuration)**<br/>
1.1. ***[Configuration Syntax](#11-configuration-syntax)***<br/>
1.2. ***[CLI Arguments Aliasing](#12-cli-arguments-aliasing)***<br/>
1.3. ***[Configuration Pattern Values](#13-configuration-pattern-values)***<br/>
2. **[Items](#2-items)**<br/>
2.1. ***[Item Types](#21-item-types)***<br/>
2.1.1. *[Data Items](#211-data-items)*<br/>
2.1.1.1. [Fixed Size Data Items](#2111-fixed-size-data-items)<br/>
2.1.1.1.1. [Empty Data Items](#21111-empty-data-items)<br/>
2.1.1.1.2. [Small Data Items (1B-100KB)](#21112-small-data-items-1b-100kb)<br/>
2.1.1.1.3. [Intermediate Size Data Items (100KB-10MB)](#21113-intermediate-size-data-items-100kb-10mb)<br/>
2.1.1.1.4. [Big Data Items (10MB-100MB)](#21114-big-data-items-10mb-100mb)<br/>
2.1.1.1.5. [Very Big Data Items (100MB-10GB)](#21115-very-big-data-items-100mb-10gb)<br/>
2.1.1.1.6. [Huge Data Items (10GB-1TB)](#21116-huge-data-items-10gb-1tb)<br/>
2.1.1.1.7. [Ultimate Data Items (>=1TB)](#21117-ultimate-data-items-1tb)<br/>
2.1.1.2. [Random Size Data Items](#2112-random-size-data-items)<br/>
2.1.1.3. [Biased Random Size Data Items](#2113-biased-random-size-data-items)<br/>
2.1.2. *[Path Items](#212-path-items)*<br/>
2.1.3. *[Token Items](#213-token-items)*<br/>
2.2. ***[Items Input](#22-items-input)***<br/>
2.2.1. *[Items Input File](#221-items-input-file)*<br/>
2.2.2. *[Items Path Listing Input](#222-items-path-listing-input)*<br/>
2.2.3. *[New Items Input](#223-new-items-input)*<br/>
2.2.3.1. [Random Item Ids](#2231-random-item-ids)<br/>
2.2.3.2. [Ascending Item Ids](#2232-ascending-item-ids)<br/>
2.2.3.3. [Descending Item Ids](#2233-descending-item-ids)<br/>
2.2.3.4. [Items Id Prefix](#2234-items-id-prefix)<br/>
2.2.3.5. [Items Id Radix](#2235-items-id-radix)<br/>
2.2.3.6. [Items Id Offset](#2236-items-id-offset)<br/>
2.2.3.7. [Items Id Length](#2237-items-id-length)<br/>
2.3. ***[Items Output](#23-items-output)***<br/>
2.3.1. *[Items Output Delay](#231-items-output-delay)*<br/>
2.3.2. *[Items Output File](#232-items-output-file)*<br/>
2.3.3. *[Items Destination Path](#233-items-destination-path)*<br/>
2.3.3.1. [Constant Items Destination Path](#2331-constant-items-destination-path)<br/>
2.3.3.2. [Pattern Items Destination Path](#2332-pattern-items-destination-path)<br/>
3. **[Content](#3-content)**<br/>
3.1. ***[Uniform Random Data Payload](#31-uniform-random-data-payload)***<br/>
3.2. ***[Payload From the External File](#32-payload-from-the-external-file)***<br/>
4. **[Concurrency](#4-concurrency)**<br/>
4.1. ***[Default Concurrency Level (1)](#41-default-concurrency-level-1)***<br/>
4.2. ***[Small Concurrency Level (2-10)](#42-small-concurrency-level-2-10)***<br/>
4.3. ***[Medium Concurrency Level (11-100)](#43-medium-concurrency-level-11-100)***<br/>
4.4. ***[High Concurrency Level (101-1K)](#44-high-concurrency-level-101-1k)***<br/>
4.5. ***[Very High Concurrency Level (1K-10K)](#45-very-high-concurrency-level-1k-10k)***<br/>
4.6. ***[Huge Concurrency Level (10K-100K)](#46-huge-concurrency-level-10k-100k)***<br/>
4.7. ***[Ultimate Concurrency Level (100K-1M)](#41-ultimate-concurrency-level-100k-1m)***<br/>
5. **[Circularity](#5-circularity)**<br/>
6. **[Load Jobs](#6-load-jobs)**<br/>
6.1. ***[Load Jobs Naming](#61-load-jobs-naming)***<br/>
6.2. ***[Load Jobs Limitation](#62-load-jobs-limitation)***<br/>
6.2.1. *[Load Jobs Are Infinite by Default](#621-load-jobs-are-infinite-by-default)*<br/>
6.2.2. *[Limit Load Job by Processed Item Count](#622-limit-load-job-by-processed-item-count)*<br/>
6.2.3. *[Limit Load Job by Rate](#623-limit-load-job-by-rate)*<br/>
6.2.4. *[Limit Load Job by Processed Data Size](#624-limit-load-job-by-processed-data-size)*<br/>
6.2.5. *[Limit Load Job by Time](#625-limit-load-job-by-time)*<br/>
6.2.6. *[Limit Load Job by End of Items Input](#626-limit-load-job-by-end-of-items-input)*<br/>
7. **[Metrics Reporting](#7-metrics-reporting)**<br/>
7.1. ***[Metrics Periodic Reporting](#71-metrics-periodic-reporting)***<br/>
7.2. ***[Metrics Reporting is Suppressed for the Precondition Jobs](#72-metrics-reporting-is-suppressed-for-the-precondition-jobs)***<br/>
7.3. ***[Metrics Reporting Triggered by Load Threshold](#73-metrics-reporting-triggered-by-load-threshold)***<br/>
7.4. ***[I/O Traces Reporting](#74-io-traces-reporting)***<br/>
8. **[Load Types](#8-load-types)**<br/>
8.1. ***[Noop](#81-noop)***<br/>
8.2. ***[Create](#82-create)***<br/>
8.2.1. *[Create New Items](#821-create-new-items)*<br/>
8.2.2. *[Copy Mode](#822-copy-mode)*<br/>
8.3. ***[Read](#83-read)***<br/>
8.3.1. *[Read With Disabled Validation](#831-read-with-disabled-verification)*<br/>
8.3.2. *[Read With Enabled Validation](#832-read-with-enabled-verification)*<br/>
8.3.3. *[Partial Read](#833-partial-read)*<br/>
8.3.3.1. [Random Byte Ranges Read](#8331-random-byte-ranges-read)<br/>
8.3.3.1.1. [Single Random Byte Range Read](#93311-single-random-byte-range-read)<br/>
8.3.3.1.2. [Multiple Random Byte Ranges Read](#93312-multiple-random-byte-ranges-read)<br/>
8.3.3.2. [Fixed Byte Ranges Read](#8332-fixed-byte-ranges-read)<br/>
8.3.3.2.1. [Read From offset of N bytes to the end](#83321-read-from-offset-of-n-bytes-to-the-end)<br/>
8.3.3.2.2. [Read Last N bytes](#83322-read-last-n-bytes)<br/>
8.3.3.2.3. [Read Bytes from N1 to N2](#83323-read-bytes-from-n1-to-n2)<br/>
8.3.3.2.4. [Read Multiple Fixed Ranges](#83324-read-multiple-fixed-ranges)<br/>
8.4. ***[Update](#84-update)***<br/>
8.4.1. *[Update by Overwrite](#841-update-by-overwrite)*<br/>
8.4.2. *[Random Ranges Update](#842-random-ranges-update)*<br/>
8.4.2.1. [Single Random Range Update](#8431-single-random-range-update)<br/>
8.4.2.2. [Multiple Random Ranges Update](#8432-multiple-random-ranges-update)<br/>
8.4.3. *[Fixed Ranges Update](#843-fixed-ranges-update)*<br/>
8.4.3.1. [Overwrite from the offset of N bytes to the end](#8431-overwrite-from-the-offset-of-n-bytes-to-the-end)<br/>
8.4.3.2. [Overwrite Last N bytes](#8432-overwrite-last-n-bytes)<br/>
8.4.3.3. [Overwrite Bytes from N1 to N2](#8433-overwrite-bytes-from-n1-to-n2)<br/>
8.4.3.4. [Append](#8434-append)<br/>
8.4.3.5. [Multiple Fixed Ranges Update](#8435-multiple-fixed-ranges-update)<br/>
8.5. ***[Delete](#85-delete)***<br/>
9. **[Scenarios](#9-scenarios)**<br/>
9.1. ***[Scenarios Syntax](#91-scenarios-syntax)***<br/>
9.2. ***[Default Scenario](#92-default-scenario)***<br/>
9.3. ***[Custom Scenario File](#93-custom-scenario-file)***<br/>
9.4. ***[Job Configuration in the Scenario](#94-job-configuration-in-the-scenario)***<br/>
9.4.1. *[Override Default Configuration in the Scenario](#941-override-default-configuration-in-the-scenarion)*<br/>
9.4.2. *[Job Configuration Inheritance](#942-job-configuration-inheritance)*<br/>
9.4.3. *[Reusing The Items in the Scenario](#943-reusing-the-items-in-the-scenario)*<br/>
9.4.4. *[Environment Values Substitution in the Scenario](#944-environment-values-substitution-in-the-scenario)*<br/>
9.5. ***[Scenario Job Types](#95-scenario-job-types)***<br/>
9.5.1. *[Shell Command Job](#951-shell-command-job)*<br/>
9.5.1.1. [Blocking Shell Command Job](#9511-blocking-shell-command-job)<br/>
9.5.1.2. [Non-blocking Shell Command Job](#9512-non-blocking-shell-command-job)<br/>
9.5.2. *[Load Job](#952-load-job)*<br/>
9.5.3. *[Precondition Load Job](#953-precondition-load-job)*<br/>
9.5.4. *[Parallel Job](#954-parallel-job)*<br/>
9.5.5. *[Sequential Job](#955-sequential-job)*<br/>
9.5.6. *[Loop Job](#956-loop-job)*<br/>
9.5.6.1. [Loop by Count](#9561-loop-by-count)<br/>
9.5.6.2. [Loop by Range](#9562-loop-by-range)<br/>
9.5.6.3. [Loop by Sequence](#9563-loop-by-sequence)<br/>
9.5.6.4. [Infinite Loop](#9564-infinite-loop)<br/>
9.5.7. *[Mixed Load Job](#957-mixed-load-job)*<br/>
9.5.7.1. [Separate Configuration in the Mixed Load Job](#9571-separate-configuration-in-the-mixed-load-job)<br/>
9.5.7.2. [Weighted Load Job](#9572-weighted-load-job)<br/>
9.5.8. *[Chain Load Job](#958-chain-load-job)*<br/>
9.5.8.1. [Separate Configuration in the Chain Load Job](#9581-separate-configuration-in-the-chain-load-job)<br/>
9.5.8.2. [Delay Between Operations in the Chain Load Job](#9582-delay-between-operations-in-the-chain-load-job)<br/>
10. **[Storage Driver](#10-storage-driver)**<br/>
10.1. ***[Distributed Storage Drivers](#101-distributed-storage-drivers)***<br/>
10.1.1. *[Single Local Separate Storage Driver Service](#1011-single-loacal-separate-storage-driver-service)*<br/>
10.1.2. *[Many Local Separate Storage Driver Services (at different ports)](#1012-many-local-separate-storage-driver-services-at-different-ports)*<br/>
10.1.3. *[Single Remote Storage Driver Service](#1013-single-remote-storage-driver-service)*<br/>
10.1.4. *[Many Remote Storage Driver Services](#1014-many-remote-storage-driver-services)*<br/>
10.1.5. *[Large Count of Remote Storage Driver Services](#1015-large-count-fo-remote-storage-driver-services)*<br/>
10.2. ***[Preparing the Storage](#102-prepraring-the-storage)***<br/>
10.2.1. *[Auth Token Precondition Hook](#1021-auth-token-precondition-hook)*<br/>
10.2.2. *[Destination Path Precondition Hook](#1022-destination-path-precondition-hook)*<br/>
10.3. ***[Filesystem Storage Driver](#103-filesystem-storage-driver)***<br/>
10.4. ***[Network Storage Driver](#104-network-storage-driver)***<br/>
10.4.1. *[Node Balancing](#1041-node-balancing)*<br/>
10.4.2. *[SSL/TLS](#1042-ssltls)*<br/>
10.4.3. *[Connection Timeout](#1043-connection-timeout)*<br/>
10.4.4. *[I/O Buffer Size Adjustment for Optimal Performance](#1044-io-buffer-size-adjustment-for-optimal-performance)*<br/>
10.4.5. *[HTTP Storage Driver](#1045-http-storage-driver)*<br/>
10.4.5.2. [Atmos](#10452-atmos)<br/>
10.4.5.2.1. [Authentication](#104521-authentication)<br/>
10.4.5.2.2. [Filesystem access](#104522-filesystem-access)<br/>
10.4.5.3. [S3](#10453-s3)<br/>
10.4.5.3.1. [Authentication](#104531-authentication)<br/>
10.4.5.3.2. [Filesystem access](#104532-filesystem-access)<br/>
10.4.5.3.3. [Versioning](#104533-versioning)<br/>
10.4.5.3.4. [Multipart Upload](#104534-multipart-upload)<br/>
10.4.5.4. [Swift](#10454-swift)<br/>
10.4.5.4.1. [Authentication](#104541-authentication)<br/>
10.4.5.4.2. [Versioning](#104542-versioning)<br/>
10.4.5.4.3. [Create Dynamic Large Objects](#104543-create-dynamic-large-objects)<br/>


# 1. Configuration

## 1.1. Configuration Syntax

com.emc.mongoose.tests.unit.ValidateConfigTest

## 1.2. CLI Arguments Aliasing

com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest

## 1.3. Configuration Pattern Values

TODO

# 2. Items

## 2.1. Item Types

### 2.1.1. Data Items

#### 2.1.1.1. Fixed Size Data Items

##### 2.1.1.1.1. Empty Data Items

TODO

##### 2.1.1.1.2. Small Data Items (1B-100KB)

com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

##### 2.1.1.1.3. Intermediate Size Data Items (100KB-10MB)

com.emc.mongoose.tests.system.CreateNoLimitHighConcurrencyTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest

##### 2.1.1.1.4. Big Data Items (10MB-100MB)

com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest

##### 2.1.1.1.5. Very Big Data Items (100MB-10GB)

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

##### 2.1.1.1.6. Huge Data Items (10GB-1TB)

TODO

##### 2.1.1.1.7. Ultimate Data Items (>=1TB)

TODO

#### 2.1.1.2. Random Size Data Items

TODO

#### 2.1.1.3. Biased Random Size Data Items

TODO

### 2.1.2. Path Items

TODO

### 2.1.3. Token Items

TODO

## 2.2. Items Input

### 2.2.1. Items Input File

com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

### 2.2.2. Items Path Listing Input

com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.unit.BufferingInputBaseTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest

### 2.2.3. New Items Input

### 2.2.3.1. Random Item Ids

com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest

### 2.2.3.2. Ascending Item Ids

TODO

### 2.2.3.3. Descending Item Ids

TODO

### 2.2.3.4. Items Id Prefix

TODO

### 2.2.3.5. Items Id Radix

TODO

### 2.2.3.6. Items Id Offset

TODO

### 2.2.3.7. Items Id Length

TODO

## 2.3. Items Output

### 2.3.1. Items Output Delay

TODO

### 2.3.2. Items Output File

com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest

### 2.3.3. Items Destination Path

#### 2.3.3.1. Constant Items Destination Path

com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

#### 2.3.3.2. Pattern Items Destination Path

TODO

# 3. Content

## 3.1. Uniform Random Data Payload

TODO

## 3.2. Payload From the External File

TODO

# 4. Concurrency

## 4.1. Default Concurrency Level (1)

com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest

## 4.2. Small Concurrency Level (2-10)

com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

## 4.3. Medium Concurrency Level (11-100)

com.emc.mongoose.tests.system.CreateByTimeTest

## 4.4. High Concurrency Level (101-1K)

com.emc.mongoose.tests.system.CreateNoLimitHighConcurrencyTest
com.emc.mongoose.tests.system.ReadBucketListingTest

## 4.5. Very High Concurrency Level (1K-10K)

*Manual testing only is applicable.*

## 4.6. Huge Concurrency Level (10K-100K)

*Manual testing only is applicable.*

## 4.7. Ultimate Concurrency Level (100K-1M)

*Manual testing only is applicable.*

# 5. Circularity

com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest

# 6. Load Jobs

## 6.1. Load Jobs Naming

com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

## 6.2. Load Jobs Limitation

### 6.2.1. Load Jobs Are Infinite by Default

com.emc.mongoose.tests.system.CreateNoLimitHighConcurrencyTest

### 6.2.2. Limit Load Job by Processed Item Count

com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

### 6.2.3. Limit Load Job by Rate

com.emc.mongoose.tests.unit.RateThrottleTest

### 6.2.4. Limit Load Job by Processed Data Size

com.emc.mongoose.tests.system.ReadBigDataItemsTest

### 6.2.5. Limit Load Job by Time

com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest

### 6.2.6. Limit Load Job by End of Items Input

com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

# 7. Metrics Reporting

## 7.1. Metrics Periodic Reporting

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

## 7.2. Metrics Reporting is Suppressed for the Precondition Jobs

TODO

## 7.3. Metrics Reporting Triggered by Load Threshold

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest

## 7.4. I/O Traces Reporting

com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest

# 8. Load Types

## 8.1. Noop

TODO

## 8.2. Create

### 8.2.1. Create New Items

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

### 8.2.2. Copy Mode

com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

## 8.3. Read

### 8.3.1. Read With Disabled Validation

com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest

### 8.3.2. Read With Enabled Validation

com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest

### 8.3.3. Partial Read

#### 8.3.3.1. Random Byte Ranges Read

##### 8.3.3.1.1. Single Random Byte Range Read

com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest

##### 8.3.3.1.2. Multiple Random Byte Ranges Read

com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest

#### 8.3.3.2. Fixed Byte Ranges Read

##### 8.3.3.2.1. Read from offset of N bytes to the end

TODO

##### 8.3.3.2.2. Read Last N bytes

TODO

##### 8.3.3.2.3. Read Bytes from N1 to N2

com.emc.mongoose.tests.system.ReadSingleFixedRangesTest

##### 8.3.3.2.4. Read Multiple Fixed Ranges

com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest

## 8.4. Update

### 8.4.1. Update by Overwrite

TODO

### 8.4.2. Random Ranges Update

#### 8.4.2.1. Single Random Range Update

com.emc.mongoose.tests.system.ReadCircularUpdatedTest

#### 8.4.2.2. Multiple Random Ranges Update

com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest

### 8.4.3. Fixed Ranges Update

#### 8.4.3.1. Overwrite from the offset of N bytes to the end

TODO

#### 8.4.3.2. Overwrite Last N bytes

TODO

#### 8.4.3.3. Overwrite Bytes from N1 to N2

TODO

#### 8.4.3.4. Append

com.emc.mongoose.tests.system.CircularAppendTest

#### 8.4.3.5. Multiple Fixed Ranges Update

TODO

## 8.5. Delete

TODO

# 9. Scenarios

## 9.1. Scenarios Syntax

com.emc.mongoose.tests.unit.ValidateScenariosTest

## 9.2. Default Scenario

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.CreateNoLimitHighConcurrencyTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest

## 9.3. Custom Scenario File

com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

## 9.4. Job Configuration in the Scenario

### 9.4.1. Override Default Configuration in the Scenario

com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

### 9.4.2. Job Configuration Inheritance

com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

### 9.4.3. Reusing The Items in the Scenario

com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

### 9.4.4. Environment Values Substitution in the Scenario

TODO

## 9.5. Scenario Job Types

### 9.5.1. Shell Command Job

#### 9.5.1.1. Blocking Shell Command Job

TODO

#### 9.5.1.2. Non-blocking Shell Command Job

TODO

### 9.5.2. Load Job

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

### 9.5.3. Precondition Load Job

com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

### 9.5.4. Parallel Job

TODO

### 9.5.5. Sequential Job

com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

### 9.5.6. Loop Job

#### 9.5.6.1. Loop by Count

TODO

#### 9.5.6.2. Loop by Range

TODO

#### 9.5.6.3. Loop by Sequence

TODO

#### 9.5.6.4. Infinite Loop

**Tests coverage**:

TODO

### 9.5.7. Mixed Load Job

#### 9.5.7.1. Separate Configuration in the Mixed Load Job

TODO

#### 9.5.7.2. Weighted Load Job

com.emc.mongoose.tests.unit.WeightThrottleTest

### 9.5.8. Chain Load Job

#### 9.5.8.1. Separate Configuration in the Chain Load Job

TODO

#### 9.5.8.2. Delay Between Operations in the Chain Load Job

TODO

# 10. Storage Driver

## 10.1. Distributed Storage Drivers

### 10.1.1. Single Local Separate Storage Driver Service

TODO

### 10.1.2. Many Local Separate Storage Driver Services (at different ports)

com.emc.mongoose.tests.system.CreateBigDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.CreateNoLimitHighConcurrencyTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.ReadSmallDataItemsMetricsThresholdTest
com.emc.mongoose.tests.system.CircularAppendTest
com.emc.mongoose.tests.system.CircularUpdateTest
com.emc.mongoose.tests.system.ReadCircularUpdatedTest
com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomRangesTest
com.emc.mongoose.tests.system.ReadSingleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleFixedRangesTest
com.emc.mongoose.tests.system.ReadUpdatedMultipleRandomRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

### 10.1.3. Single Remote Storage Driver Service

TODO

### 10.1.4. Many Remote Storage Driver Services

TODO

### 10.1.5. Large Count of Remote Storage Driver Services

TODO

## 10.2. Preparing the Storage

### 10.2.1. Auth Token Precondition Hook

TODO

### 10.2.2. Destination Path Precondition Hook

com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

## 10.3. Filesystem Storage Driver

com.emc.mongoose.tests.system.ReadSingleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleRandomFileRangesTest
com.emc.mongoose.tests.system.ReadMultipleFixedFileRangesTest
com.emc.mongoose.tests.system.CopyFilesUsingDirectoryListingItemsInputTest
com.emc.mongoose.tests.system.CopyFilesUsingItemsInputFileTest

## 10.4. Network Storage Driver

### 10.4.1. Node Balancing

TODO

### 10.4.2. SSL/TLS

TODO

### 10.4.3. Connection Timeout

TODO

### 10.4.4. I/O Buffer Size Adjustment for Optimal Performance

com.emc.mongoose.tests.system.CreateBigDataItemsTest
com.emc.mongoose.tests.system.CreateByTimeTest
com.emc.mongoose.tests.system.ReadBigDataItemsTest
com.emc.mongoose.tests.system.ReadBucketListingTest
com.emc.mongoose.tests.system.S3MpuTest
com.emc.mongoose.tests.system.SwiftCreateDloTest

### 10.4.5. HTTP Storage Driver

#### 10.4.5.2. Atmos 

##### 10.4.5.2.1. Authentication

TODO

##### 10.4.5.2.2. Filesystem access

TODO

#### 10.4.5.3. S3

##### 10.4.5.3.1. Authentication

TODO

##### 10.4.5.3.2. Filesystem access

TODO

##### 10.4.5.3.3. Versioning

TODO

##### 10.4.5.3.4. Multipart Upload

com.emc.mongoose.tests.system.S3MpuTest

#### 10.4.5.4. Swift

##### 10.4.5.4.1. Authentication

TODO

##### 10.4.5.4.2. Versioning

TODO

##### 10.4.5.4.3. Create Dynamic Large Objects

com.emc.mongoose.tests.system.SwiftCreateDloTest

