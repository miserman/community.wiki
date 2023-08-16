Community data sites are websites that allow for data exploration without a server.

## Background

### Data Exploration
Part of data exploration can be thought of in terms of a _data view_. Say we have a database with many observations of many variable. Conditions on those observations and variables create a window, which provides a more digestible view (subset) of the data set. Data exploration, then, involves moving this window around by adding and editing conditions and viewing the results:

```mermaid
stateDiagram
direction LR
  Database --> Dataview
  Dataview --> User
  User --> Dataview
  Dataview --> Database
```

We might break this down further as we start to think about the design and implementation of a data exploration system:

```mermaid
flowchart RL
  subgraph Processer
    Database --> view{{Dataview}}
    view -.-> Database
  end
  subgraph User Interface
    view ---> Display
    input_a(Input A) -.-> view
    input_b(Input B) -.-> view
  end
  subgraph User
    Display --> senses(Senses)
    senses --> mind{{Mind}}
    mind -- Analyze --> mind
    mind -.-> Appendages
    Appendages -.-> input_a
    Appendages -.-> input_b
  end
```

Here we can better see how the data view, in conjunction with a user interface, acts as an interface layer between the data and user -- the data view collects potentially many inputs to define a subset, then requests that subset and displays it to the user.

### Website Architecture

Traditionally, websites that allowed users to explore data relied on a server to receive the user's request, process that data, then sent them updated outputs:

```mermaid
sequenceDiagram
  Server -->> Browser: Send initial web page
  Browser -->> User: Display web page
  User ->> Browser: Select variable x
  Browser ->> Browser: Update view: variable = x
  Browser ->> Server: Request data in view
  Server ->> Server: Reprocess data
  Server -->> Browser: Processed data
  Browser -->> User: Show data
  User ->> Browser: Filter x > mean(x)
  Browser ->> Browser: Update view: variable = x, subset = x > mean(x)
  Browser ->> Server: Request data in view
  Server ->> Server: Reprocess data
  Server -->> Browser: Processed data
  Browser -->> User: Show data
```

Now, more data can be sent initially and more processing can be done in the browser, which means we can cut out much of the server's role:

```mermaid
sequenceDiagram
  Server -->> Browser: Send initial web page
  Server -->> Browser: Send data
  Browser -->> User: Display web page
  User ->> Browser: Select variable x
  Browser ->> Browser: Update view: variable = x
  Browser ->> Browser : Reprocess data
  Browser -->> User: Show data
  User ->> Browser: Filter x > mean(x)
  Browser ->> Browser: Update view: variable = x, subset = x > mean(x)
  Browser ->> Browser : Reprocess data
  Browser -->> User: Show data
```

## Community Sites

Community's data sites are built in part on its [data documentation](./Data-Documentation) mechanism, which preprocesses the data and adds external variable information if provided.

Once data are provided and documented, the design of the site has to be specified in an R script, `site.R`.

The [Community Example](https://github.com/uva-bi-sdad/community_example) site is an example.

Like the standalone data documentation process, the site building process has to be initialized once with [init_site()](../blob/main/R/init_site.R), and then rebuilt whenever data are added or the design is changed with [site_build()](../blob/main/R/site_build.R).

The `init_site` function creates `build.R` and `site.R` files, which specify an example site that can be built right away:

```r
dir <- tempdir()
init_site(dir)
source(paste0(dir, "/build.R"), chdir = TRUE)
site_build(dir, bundle_data = TRUE, bundle_package = TRUE, open_after = TRUE)
```

```mermaid
graph TB
  classDef file fill:#ffffff40
  init("1. init_site()") --> build[build.R]:::file
  init --> site[site.R]:::file
  run("2. source()") --> build
  build --> data[docs/data/mtcars.csv]:::file
  build --> add("data_add()")
  add --> package[docs/data/datapackage.json]:::file
  data -.-> package
  site -.-> render
  render("3. site_build()") --> siteData[docs/mtcars.json]:::file
  data --> render
  package -.-> render
  render("3. site_build()") --> index[docs/index.html]:::file
  render --> settings[docs/settings.json]:::file
  siteData -- if bundled --> index
  package -- if bundled --> settings
  settings --> index
```

Once a site is initialized, you can edit `site.R` to change the design of the site. `build.R` is only informally part of the process, but it can be used to store commands you might need to rerun when data are updated:

```mermaid
sequenceDiagram
    User ->> File System: update data.csv
    User ->> build.R: redocument data
    build.R -->> File System: rewrite datapackage.json
    User ->> site.R: edit site design
    User ->> site_build(): rebuild site
    site_build() -->> File System: rewrite data.json and index.html
    loop Design Iterations
        User ->> site.R: review site, then make more changes
        User ->> site_build(): rebuild site
        site_build() -->> File System: rewrite just index.html
    end
```

Now we can consider the whole process. The Human box contains a set of possible manual operations, which may interact with the `build.R`, `site.R`, `data.csv`, and/or `measure_info.json` files directly, and may run the `init_site()`, `data_add()`, and `site_build()` functions directly.

```mermaid
graph TB
  classDef file fill:#00000040
  subgraph Initialize
    direction TB
    init_site("init_site()") -- make template --> site[site.R]:::file
    init_site -- make template --> build_script[build.R]:::file
  end
  init_site --> do_doc{with_data?}
  do_doc --> init("init_data()")
  subgraph Build
    direction TB
    site -.-> build("site_build()")
    build --> settings[docs/settings.json]:::file
    build -- if needed --> process(data_preprocess)
    data -.-> process
    process --> datajs[data.json]:::file
    build --> html[index.html]:::file
    settings -.-> html
  end
  subgraph Human
    direction TB
    script(edit data build/update script) --> build_script
    edit(edit site design) ==> site
    provide(provide existing data) --> data
    edit_info(edit measurement metadata) --> info
  end
  subgraph Document
  init -- make template --> documentation[docs/data/datapackage.json]:::file
  add("data_add()") -- associate data file --> documentation
  info[measure_info.json]:::file -.-> add
  data[data.csv]:::file -.-> add
  end
  Human -- one time ---> init_site
  Human == after updates ==> build
  Human -- after data/info update --> add
  build_script --> data
  build_script --> add
  build_script --> build
  documentation -.-> build
```

### R Internals

Design of the site is specified in R, through functions like [page_navbar()](../blob/main/R/page_navbar.R), [input_number()](../blob/main/R/input_number.R), and [output_plot()](../blob/main/R/output_plot.R). These functions take in some settings like display text and ID,
and write the HTML snippet for the given component. Some components also write settings separately, which end up in a common settings object. Together, these effectively pass information from the user, through R, to the site's HTML and JSON.

For instance, the [input_button()](../blob/main/R/input_button.R) function enables a data export feature, which has options like `table_format`:

```mermaid
graph TB
  classDef left text-align: left
  User((User)) -- R --> input("input_button(<br />&nbsp;&nbsp;&quot;Export Subset&quot;, &quot;export&quot;, id = &quot;b1&quot;,<br />&nbsp;&nbsp;query = list(table_format = &quot;tall&quot;)<br />)"):::left
  input -- HTML --> HTML["&lt;button type=&quot;button&quot; id=&quot;b1&quot;&gt;<br />&nbsp;&nbsp;Export Subset<br />&lt;/button&gt;"]:::left
  input -- JSON --> JSON["{<br />&nbsp;&nbsp;&quot;button&quot;: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&quot;b1&quot;: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;effect&quot;: &quot;export&quot;,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&quot;query&quot;: {&quot;table_format&quot;: &quot;tall&quot;}<br />&nbsp;&nbsp;&nbsp;&nbsp;}<br />&nbsp;&nbsp;}<br />}"]:::left
```

These functions are specified in a single R file (`site.R` by default), which is read in by [site_build()](../blob/main/R/site_build.R). `site_build` runs each specification function within a common environment, which collects their written HTML snippets and settings, and inserts them into the final `index.html` file. Settings are also written to a separate `settings.json` file, but this is inserted into the head of `index.html`.

### JavaScript Internals

When the site is run in a browser, one of the first things it does is retrieve the JavaScript library ([community.js](../blob/main/dev/community.js)) used to manage the data and interface interactions.

One of the first things the community library does is initialize the data and all of the inputs and outputs:

#### Data Initialization

For data, initialization means first checking if a dataset is available, and requesting it from the server if it is not. If data has been included in the HTML (`bundle_data = TRUE`), all datasets will be available right away, so no request is made. Once a dataset it available, it is preprocessed to map its entities. This process is all a part of the data handler ([data_handler.js](../blob/main/dev/data_handler.js)); when constructed (`new DataHandler(site)`), the default dataset is preprocessed:

```mermaid
graph TD
  data((dataset a)) --> loaded{{"loaded['a']?"}}
  subgraph Load Data
    loaded -- No --> retrieve
  end
  loaded -- Yes --> ingest_data
  retrieve -- on receipt --> ingest_data
  ingest_data --> load_id_maps
  subgraph Load Entity Map
    load_id_maps --> has_map{{has_map?}}
    has_map -- Yes --> idmap{{"data_maps['a'].retrieved?"}}
    idmap -- No --> request
    idmap -- Yes --> ingest_map
    request -- on receipt --> ingest_map
  end
  ingest_map --> map_entities
  has_map -- No --> map_entities
```

This process can be triggered dynamically for each dataset.

#### Input and Output Initialization

For inputs and outputs, each `input_` and `output_` R function has a corresponding `type`. These types are used to associate the initial input and output components with JavaScript structures and methods. Initializing inputs sometimes also involves retrieving information from the data, such as sets of entities or variables that can be selected from.

```mermaid
graph TB
  e((e: HTML Element)) --> init("init_input/output(e)")
  init -- create initial structure --> u["_u[e.id] = {...}"]
  element["elements[e.type]"] -- bind methods --> u
  init -- retrieve abstract element --> element
  u -- initialize --> e_init("_u[e.id].init()")
  e_init -- update --> e
```

#### Site State

The initialization process establishes an initial state. States are primarily handled by one or more `dataview`s, which provide an interface between the inputs, data, and outputs. When an input changes (such as when a user selects a different variable), a queueing and refreshing process is triggered:

```mermaid
graph TB
  user((User)) -- makes selection --> u[u: select element]
  u --> listener("u.listener()")
  listener --> set("u.set()")
  set -- update selection --> u
  set --> request_queue("request_queue()")
  request_queue -- debounce --> request_queue
  request_queue --> run_queue("run_queue()")
  run_queue --> refresh("refresh_conditions()")
  u -. updated state .-> refresh
  refresh -- if stale, for d in dependents --> is_dataview{{is d dataview?}}
  is_dataview -- Yes --> dataview("conditionals.dataview()")
  dataview -- check state --> dataview
  dataview -- if stale --> reprocess("reprocess data")
  reprocess -- update data selections --> dataview
  dataview --> request_queue
  is_dataview -- No --> d_update("d.update()")
```