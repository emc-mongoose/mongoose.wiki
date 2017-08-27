# Automated Testing

## Functional Tests

### Unit Tests

```bash
./gradlew clean :tests:unit:test
```

### System Tests

The system tests use the [JUnit parameterization](https://github.com/junit-team/junit4/wiki/Parameterized-tests). The parameter values are taken from the environment. The list of the system tests parameters below:

| Parameter Name | Acceptable Values                      | Values Meaning
|----------------|----------------------------------------|----------------
| STORAGE_TYPE   | amzs3, atmos, emc-s3, fs, swift        | (the same)
| DRIVER_COUNT   | local, distributed                     | 1, 2
| CONCURRENCY    | unlimited, single, small, medium, high | 0, 1, 10, 100, 1000
| ITEM_SIZE      | empty, small, medium, large, huge      | 0, 10KB, 1MB, 100MB, 10GB

To run the system tests for the particular case use the commands like
below:

```bash
export STORAGE_TYPE=amzs3
export DRIVER_COUNT=distributed
export CONCURRENCY=medium
export ITEM_SIZE=large
./gradlew clean :tests:perf:test
```

Note that some system tests will not run for some parameter values. The acceptable parameter values are declared explicitly in the `.travis.yml` file.

## Component Tests

### Performance Tests

```bash
./gradlew clean :tests:perf:test
```