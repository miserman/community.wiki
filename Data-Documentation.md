The data documentation process is a means of creating data package files, generally following the [Frictionless](https://specs.frictionlessdata.io/data-package) standard.

Data packages are JavaScript Object Notation (JSON) files that include general information about one or more tabular data files. The `resources` entry is an array of objects, which each represent a separate data file. These entries include information about the file itself (such as name and MD5 hash) and about the variables it contains in columns. The information about variables includes summary information from the data file (such as range and number of missings), and metadata about the variable (such as a description and source).

Two functions are associated with data documentation: [init_data()](../blob/main/R/init_data.R) creates the package template, and [data_add()](../blob/main/R/data_add.R) reads in a data file (and potentially metadata) to create a resources entry for it:

```mermaid
graph LR
  classDef file fill:#ffffff40
  init("init_data()") -- create template --> doc[datapackage.json]
  init --> add("data_add()")
  meta[measure_info.json]:::file -- if provided --> add
  data[data.csv]:::file --> add
  add -- add/update resources entry --> doc
```

This sort of data documentation is meant to be an ongoing process, which starts with `init_data` once, then repeats `data_add` whenever the data files are updated:

```mermaid
sequenceDiagram
    participant User
    participant Script
    User ->> R : init_data()
    R ->> File System : create datapackage.json template
    loop create / update
        User ->> Script : edit data creation / manipulation code
        User ->> File System : edit measurement metadata (measure_info.json)
        User ->> R : run Script
        note over Script,File System : data
        Script ->> R : User's custom code
        R ->> File System : create / update data.csv file
        note over Script,File System : documentation
        Script ->> R : data_add()
        File System -->> R : read datapackage.json, data.csv, and measure_info.json
        R ->> File System : update datapackage.json
    end
```