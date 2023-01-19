Community data sites are websites that allow for data exploration without a server.

## Background

### Data Exploration
Part of data exploration can be thought of in terms of a _data view_. Say we have a database with many observations of many variable. Conditions on those observations and variables create a window, which provides a more digestible view of the data. Data exploration, then, involves moving this window around by adding and editing conditions -- the data view requests a subset of data and shows it to the user, and the user sends back updated specifications to the data view:

```mermaid
stateDiagram
direction LR
  Database --> Dataview
  Dataview --> User
  User --> Dataview
  Dataview --> Database
```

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

Community's data sites are built in part on its [data documentation](../Data-Documentation) mechanism, which preprocesses the data and adds external variable information if provided.

Once data are provided and documented, the design of the site has to be specified in an R script, `site.R`.

Like the standalone data documentation process, the site building process has to be initialized once with [init_site()](../../blob/main/R/init_site.R), and then rebuilt whenever data are added or the design is changed with [site_build()](../../blob/main/R/site_build.R).

```mermaid
graph TB
  subgraph Initialize
    direction TB
    init_site("init_site()") -- make template --> site[site.R]
    init_site -- make tempate --> build_script[build.R]
  end
  Initialize --> do_doc{with_data?}
  do_doc --> init("init_data()")
  subgraph Build
    direction TB
    site ==> build("site_build()")
    build --> settings[docs/settings.json]
    build --> process(data_preprocess)
    data --> process
    process --> datajs[data.json]
    build --> html[index.html]
    settings --> html
  end
  subgraph Human
    direction TB
    script(edit data build/update script) --> build_script
    edit(edit site design) ==> site
    provide(provide existing data) --> data
  end
  subgraph Document
  init -- make template --> documentation[docs/datapackage.json]
  add("data_add()") -- associate data file --> documentation
  data[data.csv] --> add
  end
  Human -- when first creating site --> init_site
  Human == after updates ==> build
  Human -- after data update --> add
  build_script --> data
  documentation --> build
```