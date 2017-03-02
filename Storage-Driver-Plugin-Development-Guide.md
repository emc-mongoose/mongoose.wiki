# Common Steps

* Put the file into the `resources/META-INF/services` with name
    `com.emc.mongoose.storage.driver.StorageDriver`. There should be at least one line in the
    file. Each line should contain only the fully qualified storage driver implementation class
    name.
* Implement the custom storage driver by coding the abstract methods.
* Build the storage driver implementation jar file.
* Put the storage driver implementation jar file into the Mongoose's classpath.

# NIO Storage Driver Implementation

* Reference implementations:

    `com.emc.mongoose.storage.driver.nio.fs.BasicFileStorageDriver`
    
* Extend class:

    `com.emc.mongoose.storage.driver.nio.base.NioStorageDriverBase`
    
* Implementation class full name pattern:
    
    `[<ANY_PREFIX>.\]mongoose.storage.driver.nio.<STORAGE_TYPE>.<CUSTOM_CLASS_NAME>;`
    
* Methods to implement:
    
    1. `void invokeNio(O ioTask)`
    2. `boolean createPath(String path)`
    3. `List<I> list(
            ItemFactory<I> itemFactory, String path, String prefix, int idRadix, I lastPrevItem,
            int count
        )`
    4. `void adjustIoBuffers(SizeInBytes avgDataItemSize, IoType ioType)`

# Netty-Based Storage Driver Implementation

* Reference implementations:

    N/A
    
* Extend class:

    com.emc.mongoose.storage.driver.net.base.NetStorageDriverBase
    
* Implementation class full name pattern:
    
    `[<ANY_PREFIX>.]mongoose.storage.driver.net.<STORAGE_TYPE>.<CUSTOM_CLASS_NAME>`

## HTTP Storage Driver Implementation

* Reference implementations:

    com.emc.mongoose.storage.driver.nio.fs.BasicFileStorageDriver
    
* Extend class:

    com.emc.mongoose.storage.driver.nio.base.NioStorageDriverBase
    
* Implementation class full name pattern:
    
    `[<ANY_PREFIX>.]mongoose.storage.driver.nio.<STORAGE_TYPE>.<CUSTOM_CLASS_NAME>`
