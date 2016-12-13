# Introduction

Sometimes it's neccessary to perform several I/O operations on each of items (files/objects/etc) asynchronously. For example, the basic load job performs a single I/O operation on each item. Than another basic load job may perform another single I/O operation on the items passed the previous load job. If the so called chain load job is used each item is processed with a sequence of the I/O operations independently. For example create the items, after each item is created read it immediately, update and read again, then delete.

# Requirements

1. Support the configurable delay between the I/O operations. Disabled by default.
2. Be able to perform the different I/O operations on the different set of the storage nodes. For example, create the items on one set of storage nodes then read each created item from another set of storage nodes.

# Limitations

TODO

# Configuration

The chain load job is supported on the scenario engine level.
```json
"type" : "chain",
"config" : [
    {
        ...
    }, {
        ...
    }, {
        ...
    }
]
```

# Reporting

TODO