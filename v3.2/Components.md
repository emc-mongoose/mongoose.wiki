# Description

| Name                          | File                                       | Description
| ----------------------------- | ------------------------------------------ | -------------------------------------------
| common                        | mongoose-common.jar                        | Common functionality
| runner                        | mongoose.jar                               | Runner (entry point)
| load-generator                | mongoose-load-generator.jar                | I/O tasks generator 
| load-monitor                  | mongoose-load-monitor.jar                  | Monitor functionality
| model                         | mongoose-model.jar                         | Model
| storage-driver-base           | mongoose-storage-driver-base.jar           | Basic storage driver functionality
| storage-driver-builder        | mongoose-storage-driver-builder.jar        | Storage driver builder functionality
| storage-driver-net-base       | mongoose-storage-driver-net-base.jar       | Abstract netty-based network storage driver
| storage-driver-net-http-base  | mongoose-storage-driver-net-http-base.jar  | Abstract webstorage driver
| storage-driver-net-http-s3    | mongoose-storage-driver-net-http-s3.jar    | Amazon S3 storage driver
| storage-driver-net-http-swift | mongoose-storage-driver-net-http-swift.jar | OpenStack Swift storage driver
| storage-driver-nio-base       | mongoose-storage-driver-nio-base.jar       | Abstract non-blocking storage driver
| storage-driver-nio-fs         | mongoose-storage-driver-nio-fs.jar         | Filesystem storage driver
| storage-driver-service        | mongoose-storage-driver-service.jar        | Storage driver service
| storage-mock                  | mongoose-storage-mock.jar                  | Webstorage mock
| ui                            | mongoose-ui.jar                            | UI (CLI, logging, configuration, GUI, etc)
| tests-perf                    | mongoose-tests-perf.jar                    | Automated performance tests
| tests-system                  | mongoose-tests-system.jar                  | System tests
| tests-unit                    | mongoose-tests-unit.jar                    | Unit tests

# Storage Drivers Inheritance

```
storage-driver-base
|── storage-driver-net-base
|   └── storage-driver-net-http-base
|       |── storage-driver-net-http-atmos
|       |── storage-driver-net-http-s3
|       └── storage-driver-net-http-swift
└── storage-driver-nio-base
    └── storage-driver-nio-fs
```

