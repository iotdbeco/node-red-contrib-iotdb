# Node-RED IoTDB Nodes

This package provides Node-RED nodes for connecting to Apache IoTDB and
executing SQL queries through the REST API.

## Install

Install this package into the Node-RED user directory using the palette manager
or the standard Node-RED package installation workflow. Restart Node-RED after
installation.

## Configure

Add an **IoTDB query** node and create an **IoTDB server** configuration. Set
the REST host and port (default `18080`), HTTP or HTTPS, SQL model (`Tree` or
`Table`), username, password, request timeout, and maximum query row count.

Connect an Inject or Function node. The query node accepts a SQL string in
`msg.payload`, an object containing a string `msg.payload.sql`, or SQL entered
in the node editor. The IoTDB response replaces `msg.payload`.

Tree requests use REST v2 endpoints `/rest/v2/query` and `/rest/v2/nonQuery`.
Table requests use REST v1 endpoints `/rest/table/v1/query` and
`/rest/table/v1/nonQuery`; the selected database is sent with every request.
Read statements are routed to the query endpoint and other statements to the
non-query endpoint. Set `msg.iotdb.action` to `query` or `nonQuery` to override
the classification.

For Table requests, set the database in the node or override it with
`msg.database` or `msg.iotdb.database`. Tree SQL uses fully qualified paths and
does not send a database field. Transport, HTTP, server, malformed-response,
and timeout errors use Node-RED's standard error path. Credentials are stored
by Node-RED's credential mechanism.

## Tests

The local tests use a temporary HTTP server and require no running IoTDB
instance:

```sh
npm test
```
