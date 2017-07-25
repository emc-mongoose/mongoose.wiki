# Automated Testing

## Functional Tests

### Unit Tests

```bash
./gradlew clean :tests:unit:test
```

### System Tests

The system tests use parametrization. The parameter values are taken
from the environment. The list of the system tests parameters below:

| Parameter Name | Acceptable Values |
|----------------|-------------------|
| STORAGE_DRIVER_TYPE | atmos, fs, s3, swift |
| STORAGE_DRIVER_COUNT | 1, 2 |
| STORAGE_DRIVER_CONCURRENCY | 1, 10, 100, 1000 |
| ITEM_DATA_SIZE | 0, 10KB, 1MB, 100MB, 10GB |

To run the system tests for the particular case use the commands like
below:

```bash
export STORAGE_DRIVER_TYPE=s3
export STORAGE_DRIVER_COUNT=2
export STORAGE_DRIVER_CONCURRENCY=100
export ITEM_DATA_SIZE=100MB
./gradlew clean :tests:perf:test
```

Note that some system tests will not run for some parameter values.
Each system test explicitly declares the excluding parameter values.
To determine the exclusion parameter values for the given system test
go to its source file and find the code block like below:

```java
public class ChainLoadStepTest
extends EnvConfiguredScenarioTestBase {

    ...

    static {
        EXCLUDE_PARAMS.put(KEY_ENV_STORAGE_DRIVER_CONCURRENCY, Arrays.asList(1, 1000));
        EXCLUDE_PARAMS.put(
            KEY_ENV_ITEM_DATA_SIZE,
            Arrays.asList(
                new SizeInBytes(0), new SizeInBytes("1MB"), new SizeInBytes("100MB"),
                new SizeInBytes("10GB")
            )
        );
        ...
    }

    ...
```

The system test `ChainLoadStepTest` is excluded for the concurrency
levels 1 and 100. Also it's excluded for any item data size except 10KB.

## Component Tests

### Performance Tests

```bash
./gradlew clean :tests:perf:test
```