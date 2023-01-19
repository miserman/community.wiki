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
