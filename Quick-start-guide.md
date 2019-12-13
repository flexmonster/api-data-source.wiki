This is a step by step guide to help you implement your own custom data source API server.
- [Step 1. Configure a connection in a Flexmonster report](#step-1-configure-a-connection-in-a-flexmonster-report)
- [Step 2. Create the endpoints to handle POST requests](#step-2-create-the-endpoints-to-handle-post-requests)
- [Step 3. Handle the first (handshake) request](#step-3-handle-the-first-handshake-request)
- [Step 4. Handle the request for the data structure](#step-4-handle-the-request-for-the-data-structure)
- [Step 5. Handle requests for members](#step-5-handle-requests-for-members)
- [Step 6. Handle requests for aggregated data](#step-6-handle-requests-for-aggregated-data)
- [Step 7. (more advanced) Implement filters](#step-7-more-advanced-implement-filters)
- [Step 8. (more advanced) Return data for the drill-through view](#step-8-more-advanced-return-data-for-the-drill-through-view)
- [Step 9. (more advanced) Support more aggregation functions](#step-9-more-advanced-support-more-aggregation-functions)

## Step 1. Configure a connection in a Flexmonster report

First of all, let's check want parameters should be defined in Flexmonster's `report.dataSource` to connect to your custom data source API:
```typescript
"report": {
    "dataSource": {
        "type": "api",
        "url": "http://localhost:3400",
        "index": "data-set-123"
    }
}
```
where `url` is the base URL to your API endpoints and `index` is the identifier of your data set. `index` will be sent with each request.

## Step 2. Create the endpoints to handle POST requests

Flexmonster sends a sequence of POST requests to the API endpoints in JSON format. The first step in API implementation is to create the endpoints on your server that will be ready to handle these POST requests.

Note: If Flexmonster Pivot Table is running on a different server, enable CORS.

All requests have `index` and `type` properties in the request body. There are 4 types of requests that can be distinguished by the URL path and `type` value: 
- `<url>/handshake` - *(optional)* the first (handshake) request to establish a connection between the client and server sides,
- `<url>/fields` - request for all fields with their types (i.e., meta object or schema),
- `<url>/members` - request for all members of the field,
- `<url>/select` - request for data.

It is a good idea to check our [sample Node.js server](/flexmonster/api-data-source/wiki#sample-nodejs-server) or [sample .NET Core server](/flexmonster/api-data-source/wiki#sample-net-core-server) that implements Flexmonster's custom data source API for an example implementation.

## Step 3. Handle the first (handshake) request

The first request that is sent to `<url>/handshake` by Flexmonster after configuring the connection is the [handshake request](API-documentation#21-handshake-request). It is used to establish a connection between the client and server sides and exchange some basic information. The version of the client-side component is sent in this request and Flexmonster beta3 version expects any (empty) response in return.

The handshake request is optional. Even if the server side does not implement it, the Flexmonster component will proceed to the next request. 

## Step 4. Handle the request for the data structure

The next request that is sent by Flexmonster is the fields request and it is sent to `<url>/fields`. Read more details about the [fields request](API-documentation#22-fields-request) in the documentation and implement a response to it for your data set.

Custom data source API supports 3 field types: `"string"`, `"number"`, `"date"`. 
Note, that at least one aggregation has to be supported by the server side for at least one field. For example, a field in the response can have `"aggregations": ["sum"]` defined:
```json
    {
        "field": "Quantity",
        "type": "number",
        "aggregations": ["sum"]
    }
```
This means that the backend will provide aggregated data for this field and it can be selected as a measure in Flexmonster Pivot Table on the client-side.

When the response to the fields request is successfully received by Flexmonster Pivot Table, the Field List with all available fields is shown.

## Step 5. Handle requests for members

The next request to handle is the request for the field's members that is sent to `<url>/members`.

Read more details about the [members request](API-documentation#23-members-request) in the documentation and implement a response for your data set.

Now in the Field List, you will be able to select a string field for rows or for columns and retrieve its members.

## Step 6. Handle requests for aggregated data

When a field is selected for rows and/or columns and a numeric field is selected for measures in the Field List, the [select request](API-documentation#24-select-request-for-pivot-table) is sent to the endpoint `<url>/select`.

In this step handling of the `query.aggs` part of the request should be implemented (a select request can also have `query.filter` and `query.fields`, but they can be skipped for now):
```typescript
{
    "type": "select"
    "index": string,
    "query": {
        "aggs": {
            "values"[]: {
                "field": FieldObject,
                "func": string
            },
            "by": {
                "rows": FieldObject[],
                "cols": FieldObject[]
            }
        }
    }
}
```

When the response to this kind of select request is successfully received by Flexmonster, the pivot table is shown.

## Step 7. (more advanced) Implement filters

Filtering is a part of [select requests](API-documentation#24-select-request-for-pivot-table).

The UI filters are disabled for the custom data source API connection in Flexmonster by default. You can decide what filters you want to enable in Flexmonster and support on the backend. This filter configuration can be done in [the schema](API-documentation#22-fields-request). The filters can be:
- turned on all at once,
- or configured separately for fields of a certain type,
- or even defined for each field individually. 

After enabling the filters in the schema, on this step handling of the `query.filter` part of a select request should be implemented.

## Step 8. (more advanced) Return data for the drill-through view

Select requests are also responsible for retrieving data for [the drill-through view](API-documentation#26-select-request-for-drill-through-view).

In this step handling of the `query.fields` part of a select request should be implemented.

## Step 9. (more advanced) Support more aggregation functions

The same as with filters, you can decide what aggregations you want to enable in Flexmonster and support on the backend.

The supported aggregations can be defined in [the schema](API-documentation#22-fields-request) for fields of a certain type or for each field individually. The list of aggregations supported by Flexmonster for the custom data source API connection is the following: `"sum"`, `"count"`, `"distinctcount"`, `"average"`, `"median"`, `"product"`, `"min"`, `"max"`, `"percent"`, `"percentofcolumn"`, `"percentofrow"`, `"index"`, `"stdevp"`, `"stdevs"`, `"none"`.

The backend can implement either a subset of them or all of them. You can start with one, for example, `"sum"` and extend the list of supported aggregations later. Also, you can define different aggregations available for different fields.