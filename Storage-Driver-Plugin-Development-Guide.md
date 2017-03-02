# Common Steps

* Please have a look at [[Storage Driver Inheritance Hierarchy|v3.2-Components#storage-drivers-inheritance]]
* Put the file into the `resources/META-INF/services` with name
    `com.emc.mongoose.storage.driver.StorageDriver`. There should be at least one line in the
    file. Each line should contain only the fully qualified storage driver implementation class
    name.
* Implement the custom storage driver by coding the abstract methods.
* Any storage driver implementation should have the public constructor with the following arguments:
    1. load job name (`java.lang.String`)
    2. load config instance (`com.emc.mongoose.ui.config.Config.LoadConfig`)
    3. storage config instance (`com.emc.mongoose.ui.config.Config.StorageConfig`)
    4. verify data on read flag (`boolean`)
* Build the storage driver implementation jar file.
* Unzip the `mongoose-storage-driver-builder.jar` and add the path to your jar into its *MANIFEST* file's classpath, then zip it back to the jar file.
* Unzip the `mongoose-storage-driver-service.jar` and add the path to your jar into its *MANIFEST* file's classpath, then zip it back to the jar file.

# NIO Storage Driver Implementation

* Reference implementations:

    `com.emc.mongoose.storage.driver.nio.fs.BasicFileStorageDriver`
    
* Extend the class:

    `com.emc.mongoose.storage.driver.nio.base.NioStorageDriverBase`
    
* Implement interface:

    `com.emc.mongoose.model.storage.StorageDriver`
    
* Implementation class full name pattern:
    
    `[<ANY_PREFIX>.\]mongoose.storage.driver.nio.<STORAGE_TYPE>.<CUSTOM_CLASS_NAME>;`
    
* Methods to implement:
    
    1. `void invokeNio(O ioTask)`
    2. `boolean createPath(String path)`
    3. `List<I> list(ItemFactory<I> itemFactory, String path, String prefix, int idRadix, I lastPrevItem, int count)`
    4. `void adjustIoBuffers(SizeInBytes avgDataItemSize, IoType ioType)`

# Netty-Based Storage Driver Implementation

This implementation is intended to work with distributed storage with multiple endpoint nodes 
accessible via the network. Provides high-performance connection pool, simple endpoint node 
balancing, SSL/TLS functionality.  

* Reference implementations:

    N/A
    
* Extend the class `com.emc.mongoose.storage.driver.net.base.NetStorageDriverBase`

    Methods to implement:
    1. `boolean createPath(String path)`
    2. `List<I> list(ItemFactory<I> itemFactory, String path, String prefix, int idRadix, I lastPrevItem, int count)`
    3. `ChannelFuture sendRequest(Channel channel, O ioTask)`

* Extend the class `com.emc.mongoose.storage.driver.net.base.ResponseHandlerBase`

    Methods to implement:
    1. `void handle(Channel channel, O ioTask, N msg)`
    
* Implement the interface:

    `com.emc.mongoose.storage.driver.net.base.NetStorageDriver`
    
* Implementation class full name pattern:
    
    `[<ANY_PREFIX>.]mongoose.storage.driver.net.<STORAGE_TYPE>.<CUSTOM_CLASS_NAME>`

## HTTP Storage Driver Implementation

* Reference implementations:

    1. `com.emc.mongoose.storage.driver.net.http.atmos.AtmosStorageDriver`
    2. `com.emc.mongoose.storage.driver.net.http.s3.S3StorageDriver`
    3. `com.emc.mongoose.storage.driver.net.http.swift.SwiftStorageDriver`
    
* Extend the class `com.emc.mongoose.storage.driver.net.http.base.HttpStorageDriverBase`

    Methods to implement:
    1. `boolean createPath(String path)`
    2. `List<I> list(ItemFactory<I> itemFactory, String path, String prefix, int idRadix, I lastPrevItem, int count)`
    3. `HttpMethod getTokenHttpMethod(IoType ioType)`
    4. `HttpMethod getPathHttpMethod(IoType ioType)`
    5. `String getTokenUriPath(I item, String srcPath, String dstPath, IoType ioType)`
    6. `String getPathUriPath(I item, String srcPath, String dstPath, IoType ioType)`
    7. `void applyMetaDataHeaders(final HttpHeaders httpHeaders)`
    8. `void applyAuthHeaders(HttpMethod httpMethod, String dstUriPath, HttpHeaders httpHeaders)`
    9. `void applyCopyHeaders(HttpHeaders httpHeaders, String srcPath)`
    
* Extend class `com.emc.mongoose.storage.driver.net.http.base.HttpResponseHandlerBase`
   
   Methods to implement:
   1. `void handleResponseHeaders(O ioTask, HttpHeaders responseHeaders)`

* Implement the interface:

    `com.emc.mongoose.storage.driver.net.http.base.HttpStorageDriver`
    
* Implementation class full name pattern:
    
    `[<ANY_PREFIX>.]mongoose.storage.driver.net.http.<CUSTOM_API_NAME>.<CUSTOM_CLASS_NAME>`
