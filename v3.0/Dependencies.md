| Group                      | Name                         | Version     | Linkage  | License                          | Dependant Modules |
|----------------------------|------------------------------|-------------|----------|----------------------------|-------------------|
| commons-codec              | commons-codec                | 1.10        | Dynamic  | Apache 2.0                       | model, storage-mock |
| org.apache.commons         | commons-collections4         | 4.1         | Dynamic  | Apache 2.0                       | common, model, storage-mock |
| commons-lang               | commons-lang                 | 2.6         | Dynamic  | Apache 2.0                       | common, load-monitor, storage-driver-net-base, storage-mock, ui |
| commons-io                 | commons-io                   | 2.5         | Dynamic  | Apache 2.0                       | storage-driver-nio-fs
| com.lmax                   | disruptor                    | 3.3.4       | Dynamic  | Apache 2.0                       | run, storage-driver-service, storage-mock |
| it.unimi.dsi               | fastutil                     | 7.0.13      | Static * | Apache 2.0                       | load-monitor, run |
| com.fasterxml.jackson.core | jackson-databind             | 2.8.4       | Dynamic  | Apache 2.0                       | storage-driver-net-http-swift, storage-mock, ui |
| org.javassist              | javassist                    | 3.21.0-GA   | Dynamic  | Apache 2.0, LGPL 2.1, MPL 1.1 ** | storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-mock |
| org.jmdns                  | jmdns                        | 3.5.1       | Dynamic  | Apache 2.0                       | storage-mock |
| org.apache.logging.log4j   | log4j-api                    | 2.7         | Dynamic  | Apache 2.0                       | load-generator, load-monitor, run, storage-driver-base, storage-driver-builder, storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-driver-nio-base, storage-driver-nio-fs, storage-driver-service, storage-mock, ui |
| org.apache.logging.log4j   | log4j-core                   | 2.7         | Dynamic  | Apache 2.0                       | load-generator, load-monitor, run, storage-driver-base, storage-driver-builder, storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-driver-nio-base, storage-driver-nio-fs, storage-driver-service, storage-mock, ui |
| org.apache.logging.log4j   | log4j-jul                    | 2.7         | Dynamic  | Apache 2.0                       | load-generator, load-monitor, run, storage-driver-base, storage-driver-builder, storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-driver-nio-base, storage-driver-nio-fs, storage-driver-service, storage-mock, ui |
| org.apache.logging.log4j   | log4j-iostreams              | 2.7         | Dynamic  | Apache 2.0                       | ui |
| io.dropwizard.metrics      | metrics-core                 | 3.1.2       | Dynamic  | Apache 2.0                       | load-monitor, model, storage-mock |
| io.netty                   | netty-buffer                 | 4.1.6.Final | Dynamic  | Apache 2.0                       | storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-mock |
| io.netty                   | netty-common                 | 4.1.6.Final | Dynamic  | Apache 2.0                       | storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-mock |
| io.netty                   | netty-codec-http             | 4.1.6.Final | Dynamic  | Apache 2.0                       | storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-mock |
| io.netty                   | netty-handler                | 4.1.6.Final | Dynamic  | Apache 2.0                       | storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-mock |
| io.netty                   | netty-transport              | 4.1.6.Final | Dynamic  | Apache 2.0                       | storage-driver-net-base, storage-driver-http-atmos, storage-driver-net-http-base, storage-driver-net-http-s3, storage-driver-net-http-swift, storage-mock |
| io.netty                   | netty-transport-native-epoll | 4.1.6.Final | Dynamic  | Apache 2.0                       | storage-driver-net-base, storage-mock |

Notes:

(*)  The required classes are bundled with "common" module under the original java package.

(**) The particular license to use may be chosen from this set. MPL 1.1 - "Mozilla Public License 1.1".