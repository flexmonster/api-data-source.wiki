- [I. Front-end specification](#i-front-end-specification)
  - [1.1. Flexmonster report configuration](#11-flexmonster-report-configuration)
- [II. Back-end specification](#ii-back-end-specification)
  - [2.1. /handshake request](#21-handshake-request)
  - [2.2. /fields request](#22-fields-request)
  - [2.3. /members request](#23-members-request)
    - [2.3.1. FieldObject](#231-fieldobject)
    - [2.3.2. Example with a string field](#232-example-with-a-string-field)
    - [2.3.3. Example with a number field](#233-example-with-a-number-field)
    - [2.3.4. Example with a date field](#234-example-with-a-date-field)
  - [2.4. /select request for pivot table](#24-select-request-for-pivot-table)
    - [2.4.1. Example with one value](#241-example-with-one-value)
    - [2.4.2. Example with two values](#242-example-with-two-values)
    - [2.4.3. Example with a field in rows](#243-example-with-a-field-in-rows)
    - [2.4.4. Example with fields in rows and columns](#244-example-with-fields-in-rows-and-columns)
    - [2.4.5. Example with exclude members filter](#245-example-with-exclude-members-filter)
    - [2.4.6. Example with include/exclude members filter on several fields](#246-example-with-includeexclude-members-filter-on-several-fields)
    - [2.4.7. Example with a conditional filter on labels for string field](#247-example-with-a-conditional-filter-on-labels-for-string-field)
    - [2.4.8. Example with a conditional filter on labels for number field](#248-example-with-a-conditional-filter-on-labels-for-number-field)
    - [2.4.9. Example with a conditional filter on dates for date field](#249-example-with-a-conditional-filter-on-dates-for-date-field)
    - [2.4.10. Example with a conditional filter on values](#2410-example-with-a-conditional-filter-on-values)
  - [2.5. /select request for flat table](#25-select-request-for-flat-table)
    - [2.5.1. Example](#251-example)
  - [2.6. /select request for drill-through view](#26-select-request-for-drill-through-view)
    - [2.6.1. Example](#261-example)

# I. Front-end specification

## 1.1. Flexmonster report configuration

In order to connect to your custom data source API, you need to configure Flexmonster's `report.dataSource` as follows:
```typescript
"report": {
    "dataSource": {
        "type": "api",
        "url": "http://localhost:3400",
        "index": "data-set-123"
    }
}
```
| Prameters        | Description                                                            |
| ---------------- | ---------------------------------------------------------------------- |
| `type`           | `string`<br> Type of the data source. Should be `"api"`.               |
| `url`            | `string`<br> A base URL to API endpoints.                              |
| `index`          | `string`<br> Data set identificator.                                   |
| `requestHeaders` | `Object` *optional*<br> Additional custom headers in key-value format. |

# II. Back-end specification

Flexmonster sends a sequence of POST requests to the API endpoints in JSON format.

All requests have `index` and `type` properties in the request body. There are 4 types of requests that can be distinguished by the URL path and `type` value:
- `<url>/handshake` - *(optional)* the first (handshake) request to establish a connection between the client and server sides,
- `<url>/fields` - request for all fields with their types (i.e., meta object or schema),
- `<url>/members` - request for all members of the field,
- `<url>/select` - request for data.

## 2.1. `/handshake` request

It is an optional request to establish a connection between tje client and server sides. It sends the version of the client side component and expects any (empty) response in return.

**Request**
```typescript
{
    "type": "handshake"
    "version": string
}
```
| Parameters | Description                                                                             |
| ---------- | --------------------------------------------------------------------------------------- |
| `version`  | `string`<br> The version of the clinet side component that is connecting to the server. |

**Response**

Any response (empty) is acceptable.

## 2.2. `/fields` request

**Request**
```typescript
{
    "type": "fields"
    "index": string
}
```

**Response**
```typescript
{
    "fields"[]: {
        "field": string,
        "type": "string" | "number" | "date",
        "caption": string,
        "folder": string,
        "interval": string,
        "aggregations": string[],
        "filters": boolean | {
            "members": boolean,
            "query": boolean | string[],
            "valueQuery": boolean | string[]
        }
    },
    "aggregations": string[] | {
        "any": string[],
        "date": string[],
        "number": string[],
        "string": string[]
    },
    "filters": boolean | {
        "any": boolean | {
            "members": boolean,
            "query": boolean | string[],
            "valueQuery": boolean | string[]
        },
        "date": boolean | {
            "members": boolean,
            "query": boolean | string[],
            "valueQuery": boolean | string[]
        },
        "number": boolean | {
            "members": boolean,
            "query": boolean | string[],
            "valueQuery": boolean | string[]
        },
        "string": boolean | {
            "members": boolean,
            "query": boolean | string[],
            "valueQuery": boolean | string[]
        }
    },
    "sorted": boolean
}
```
| Parameters                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fields`                    | `Array`<br> Array of field objects.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `fields.field`              | `string`<br> Field's unique name that is used in the requests.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `fields.type`               | `string`<br> Field's type. Supported values are: `"string"`, `"number"`, `"date"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `fields.caption`            | `string` *optional*<br> Field's caption that appears on the UI.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `fields.folder`             | `string` *optional*<br> Field's folder that is used to organize groups of fields in the Field List. Supports nesting via `/` (e.g. `"Folder/Subfolder"`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `fields.interval`           | `string` *optional*<br> A date's aggregation interval. If the field's `type` is `"date"`, this field can have an `interval` property defined in the schema that will be included in requests and can be used by the server to group dates.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `fields.aggregations`       | `string[]` *optional*<br> Array of supported aggregation functions for the field.<br> Supported values include: `"sum"`, `"count"`, `"distinctcount"`, `"average"`, `"median"`, `"product"`, `"min"`, `"max"`, `"percent"`, `"percentofcolumn"`, `"percentofrow"`, `"index"`, `"stdevp"`, `"stdevs"`, `"none"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `fields.filters`            | `boolean \| Object` *optional*<br> Supported filters for the field. The filters are turned off by default if they are not defined in the root of the schema. The supported filters can be defined for each field individually. They can be enabled all at once by setting this property to `true`, or each filter type can be turned on separately.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `fields.filters.members`    | `boolean` *optional*<br> A configuration of an include/exclude members filter. If `true`, the members filter is enabled for the field in Flexmonster.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `fields.filters.query`      | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on labels. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the labels filter.<br> Supported conditions depend on the field type.<br><br> For the `"string"` type they are: `"equal"`, `"not_equal"`, `"begin"`, `"not_begin"`, `"end"`, `"not_end"`, `"contain"`, `"not_contain"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.<br><br> For the `"number"` type they are: `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.<br><br> For the `"date"` type they are: `"equal"`, `"not_equal"`, `"before"`, `"before_equal"`, `"after"`, `"after_equal"`, `"between"`, `"not_between"`, `"last"`, `"current"`, `"next"`. |
| `fields.filters.valueQuery` | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on values. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the values filter.<br> Supported conditions include: `"top"`, `"bottom"`, `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `aggregations`              | `string[] \| Object` *optional*<br> Supported aggregation functions.<br> They can be defined for all fields, for fields of a certain type, and for each field individually. Supported values include: `"sum"`, `"count"`, `"distinctcount"`, `"average"`, `"median"`, `"product"`, `"min"`, `"max"`, `"percent"`, `"percentofcolumn"`, `"percentofrow"`, `"index"`, `"stdevp"`, `"stdevs"`, `"none"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `aggregations.any`          | `string[] \| Object` *optional*<br> Supported aggregation functions for any field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `aggregations.date`         | `string[] \| Object` *optional*<br> Supported aggregation functions for the `"date"` field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `aggregations.number`       | `string[] \| Object` *optional*<br> Supported aggregation functions for the `"number"` field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `aggregations.string`       | `string[] \| Object` *optional*<br> Supported aggregation functions for the `"string"` field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `filters`                   | `boolean \| Object` *optional*<br> Supported filters.<br> They can be defined for all fields, for fields of a certain type, and for each field individually. The filters are turned off by default. They can be turned on all at once by setting this property to `true`, or each filter type can be configured separately for fields of a certain type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `filters.any`               | `boolean \| Object` *optional*<br> Supported filters for any field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `filters.any.members`       | `boolean` *optional*<br> A configuration of an include/exclude members filter. If `true`, the members filter is enabled in Flexmonster.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `filters.any.query`         | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on labels. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the labels filter.<br> Supported conditions depend on the field type. There are 4 common conditions for all field types that can be specified here: `"equal"`, `"not_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `filters.any.valueQuery`    | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on values. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the values filter.<br> Supported conditions include: `"top"`, `"bottom"`, `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `filters.date`              | `boolean \| Object` *optional*<br> Supported filters for the `"date"` field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `filters.date.members`      | `boolean` *optional*<br> A configuration of an include/exclude members filter. If `true`, the members filter is enabled in Flexmonster.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `filters.date.query`        | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on labels. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the labels filter.<br> Supported conditions depend on the field type. For the `"date"` type they include: `"equal"`, `"not_equal"`, `"before"`, `"before_equal"`, `"after"`, `"after_equal"`, `"between"`, `"not_between"`, `"last"`, `"current"`, `"next"`.                                                                                                                                                                                                                                                                                                                                                                                                           |
| `filters.date.valueQuery`   | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on values. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the values filter.<br> Supported conditions include: `"top"`, `"bottom"`, `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `filters.number`            | `boolean \| Object` *optional*<br> Supported filters for the `"number"` field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `filters.number.members`    | `boolean` *optional*<br> A configuration of an include/exclude members filter. If `true`, the members filter is enabled in Flexmonster.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `filters.number.query`      | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on labels. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the labels filter.<br> Supported conditions depend on the field type. For the `"number"` type they include: `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `filters.number.valueQuery` | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on values. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the values filter.<br> Supported conditions include: `"top"`, `"bottom"`, `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `filters.string`            | `boolean \| Object` *optional*<br> Supported filters for the `"string"` field type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `filters.string.members`    | `boolean` *optional*<br> A configuration of an include/exclude members filter. If `true`, the members filter is enabled in Flexmonster.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `filters.string.query`      | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on labels. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the labels filter.<br> Supported conditions depend on the field type. For the `"string"` type they include: `"equal"`, `"not_equal"`, `"begin"`, `"not_begin"`, `"end"`, `"not_end"`, `"contain"`, `"not_contain"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                            |
| `filters.string.valueQuery` | `boolean \| string[]` *optional*<br> A configuration of a conditional filter on values. This filter can be turned on by setting the property either to `true` or by specifying an array of supported conditions. If the property is set to `true`, this enables all the conditions that exist in Flexmonster for the values filter.<br> Supported conditions include: `"top"`, `"bottom"`, `"equal"`, `"not_equal"`, `"greater"`, `"greater_equal"`, `"less"`, `"less_equal"`, `"between"`, `"not_between"`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `sorted`                    | `boolean` *optional*<br> If `true`, the fields will be displayed in the same order in the Field List.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

## 2.3. `/members` request

**Request**
```typescript
{
    "type": "members"
    "index": string,
    "field": FieldObject,
    "page": number
}
```
| Parameters | Description                                                                                                                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `field`    | [`FieldObject`](#fieldobject)                                                                                                                                                                          |
| `page`     | `number`<br> Page number. It can be used to load members by parts. If the response contains `pageTotal` parameter, additional requests will be performed to load the remaining pages. Starts from `0`. |

**Response**
```typescript
{
    "members"[]: {
        "value": string | number,
        "id": string
    },
    "sorted": boolean,
    "page": number,
    "pageTotal": number
}
```
| Parameters      | Description                                                                                                                                          |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `members`       | `Array`<br> Array of members.                                                                                                                        |
| `members.value` | `string \| number`<br> Member's value. In case of `number` field it should be of type `number`. In case of `date` field it should be Unix timestamp. |
| `members.id`    | `string` *optional*<br> Member's id. Supported only for `string` fields. If defined, it is used in queries and in responses to identify member.      |
| `sorted`        | `boolean` *optional*<br> If `true`, the members order from the response will be used as AZ order on the UI.                                          |
| `page`          | `number` *optional*<br> Current page number. Starts from `0`.                                                                                        |
| `pageTotal`     | `number` *optional*<br> Total number of pages. It can be used to load members by parts.                                                              |

<a id="fieldobject"></a>
### 2.3.1. FieldObject

An object that is widely used in requests and represents a field with its properties.

**Request**
```typescript
{
    "field": string,
    "type": "string" | "number" | "date",
    "interval": string
}
```
| Parameters | Description                                                                                                                                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `field`    | `string`<br> Field's unique name.                                                                                                                                                                                                          |
| `type`     | `string`<br> Field's type. Supported values are: `"string"`, `"number"`, `"date"`.                                                                                                                                                         |
| `interval` | `string` *optional*<br> A date's aggregation interval. If the field's `type` is `"date"`, this field can have an `interval` property defined in the schema that will be included in requests and can be used by the server to group dates. |

### 2.3.2. Example with a `string` field
**Request**
```json
{
    "index": "data-set-123",
    "type": "members",
    "field": {
        "field": "city",
        "type": "string"
    },
    "page": 0
}
```
**Response**
```json
{
    "members": [
        { "value": "Toronto" }, 
        { "value": "Montreal" }, 
        { "value": "New York" }
    ]
}
```

### 2.3.3. Example with a `number` field
**Request**
```json
{
    "index": "data-set-123",
    "type": "members",
    "field": {
        "field": "price",
        "type": "number"
    },
    "page": 0
}
```
**Response**
```json
{
    "members": [
        { "value": 10 }, 
        { "value": 28 }, 
        { "value": 30 }
    ]
}
```

### 2.3.4. Example with a `date` field
**Request**
```json
{
    "index": "data-set-123",
    "type": "members",
    "field": {
        "field": "order_date",
        "type": "date"
    },
    "page": 0
}
```
**Response**
```json
{
    "members": [
        { "value": 1562889600000 }, 
        { "value": 1564617600000 }, 
        { "value": 1564963200000 }
    ]
}
```

## 2.4. `/select` request for pivot table

**Request**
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
        },
        "filter"[]: {
            "field": FieldObject,
            "include": string[] | number[],
            "exclude": string[] | number[],
            "query": {
                (condition): string | number | string[] | number[]
            },
            "value": {
                "field": FieldObject,
                "func": string
            }
        }
    },
    "page": number
}
```
| Parameters                       | Description                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `query`                          | `Object`<br> Query object.                                                                                                                                                                                                                                                                                                                                       |
| `query.aggs`                     | `Object`<br> Query aggregations.<br> The part of query that specifies what data should be aggregated and how.                                                                                                                                                                                                                                                    |
| `query.aggs.values`              | `Array`<br> Values to aggregate.<br> Fields that have at least one supported aggregation defined in the schema can be selected for the query as values.                                                                                                                                                                                                          |
| `query.aggs.values.field`        | [`FieldObject`](#fieldobject)                                                                                                                                                                                                                                                                                                                                    |
| `query.aggs.values.func`         | `string`<br> Aggregation function. Supported values include: `"sum"`, `"count"`, `"distinctcount"`, `"average"`, `"median"`, `"product"`, `"min"`, `"max"`, `"percent"`, `"percentofcolumn"`, `"percentofrow"`, `"index"`, `"stdevp"`, `"stdevs"`, `"none"`. For each field the list of supported aggregations is defined in the response to the fields request. |
| `query.aggs.by`                  | `Object`<br> Fields to aggregate by.                                                                                                                                                                                                                                                                                                                             |
| `query.aggs.by.rows`             | [`FieldObject`](#fieldobject)`[]`<br> Fields in rows.                                                                                                                                                                                                                                                                                                            |
| `query.aggs.by.cols`             | [`FieldObject`](#fieldobject)`[]`<br> Fields in columns.                                                                                                                                                                                                                                                                                                         |
| `query.filter`                   | <a id="query-filter"></a>`Array` *optional*<br> Query filters.<br> The part of query that specifies what filters should be applied.<br> Each field with filter is represented by a separate object.                                                                                                                                                              |
| `query.filter.field`             | [`FieldObject`](#fieldobject)<br> The field to apply filter to.                                                                                                                                                                                                                                                                                                  |
| `query.filter.include`           | `string[] \| number[]`<br> Field members to include. For `string` field type it is `string[]`. For `number` and `date` field types it is `number[]`.                                                                                                                                                                                                             |
| `query.filter.exclude`           | `string[] \| number[]`<br> Field members to exclude. For `string` field type it is `string[]`. For `number` and `date` field types it is `number[]`.                                                                                                                                                                                                             |
| `query.filter.query`             | `Object`<br> Conditional filter.                                                                                                                                                                                                                                                                                                                                 |
| `query.filter.query.(condition)` | `string \| number \| string[] \| number[]`<br> ***(condition)*** - condition to apply (e.g. `greater`, `less`). <br> Value for the condition.                                                                                                                                                                                                                    |
| `query.filter.value`             | `Object`<br> Value to apply a conditional filter to.                                                                                                                                                                                                                                                                                                             |
| `query.filter.value.field`       | [`FieldObject`](#fieldobject)                                                                                                                                                                                                                                                                                                                                    |
| `query.filter.value.func`        | `string`<br> Aggregation function. Supported values include: `"sum"`, `"count"`, `"distinctcount"`, `"average"`, `"median"`, `"product"`, `"min"`, `"max"`, `"percent"`, `"percentofcolumn"`, `"percentofrow"`, `"index"`, `"stdevp"`, `"stdevs"`, `"none"`. For each field the list of supported aggregations is defined in the response to the fields request. |
| `page`                           | <a id="p-page"></a>`number`<br> Page number. It can be used to load data by parts. If response contains `pageTotal` parameter, additional requests will be performed to load the remaining pages. Starts from `0`.                                                                                                                                               |

**Response**
```typescript
{
    "aggs"[]: {
        "values": {
            (field): {
                (func): number
            }
        },
        "keys": {
            (field): string
        }
    },
    "page": number,
    "pageTotal": number
}
```
| Parameters                   | Description                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `aggs`                       | `Array`<br> Aggregated data.                                                                                                 |
| `aggs.values`                | `Object`<br> Numeric values that are calculated for specific tuple.                                                          |
| `aggs.values.(field)`        | `Object`<br> ***(field)*** - field's unique name.                                                                            |
| `aggs.values.(field).(func)` | `number`<br> ***(func)*** - aggregation function. <br> Result of the calculation.                                            |
| `aggs.keys`                  | `Object` *optional*<br> Field's keys that describes specific tuple. In case it is not defined, values are treated as totals. |
| `aggs.keys.(field)`          | `string`<br> ***(field)*** - field's unique name. <br> Field's member.                                                       |
| `page`                       | <a id="p-page-res"></a>`number` *optional*<br> Current page number. Starts from `0`.                                         |
| `pageTotal`                  | <a id="p-page-total-res"></a>`number` *optional*<br> Total number of pages. It can be used to load members by parts.         |

### 2.4.1. Example with one value

**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }]
        }
    },
    "page": 0
}
```
**Response**
```json
{
    "aggs": [{
        "values": {
            "price": {
                "sum": 123
            }
        }
    }]
}
```

### 2.4.2. Example with two values

**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "aggs": {
            "values": [{
                "func": "sum", 
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }, {
                "func": "sum", 
                "field": {
                    "field": "quantity",
                    "type": "number"
                }
            }]
        }
    },
    "page": 0
}
```
**Response**
```json
{
    "aggs": [{
        "values": {
            "price": {
                "sum": 123
            },
            "quantity": {
                "sum": 5
            }
        }
    }]
}
```

### 2.4.3. Example with a field in rows
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "aggs": {
            "values": [{
                "func": "sum", 
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "city",
                    "type": "string"
                }]
            }
        }
    },
    "page": 0
}
```
**Response**
```json
{
    "aggs": [{
        "values": {
            "price": {
                "sum": 123
            }
        }
    }, {
        "keys": {
            "city": "Toronto"
        },
        "values": {
            "price": {
                "sum": 100
            }
        }
    }, {
        "keys": {
            "city": "New York"
        },
        "values": {
            "price": {
                "sum": 23
            }
        }
    }]
}
```

### 2.4.4. Example with fields in rows and columns
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "aggs": {
            "values": [{
                "func": "sum", 
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "city",
                    "type": "string"
                }],
                "cols": [{
                    "field": "color",
                    "type": "string"
                }]
            }
        }
    },
    "page": 0
}
```
**Response**
```json
{
    "aggs": [{
        "values": {
            "price": {
                "sum": 48
            }
        }
    }, {
        "keys": {
            "city": "New York"
        },
        "values": {
            "price": {
                "sum": 20
            }
        }
    }, {
        "keys": {
            "city": "Toronto"
        },
        "values": {
            "price": {
                "sum": 28
            }
        }
    }, {
        "keys": {
            "color": "blue"
        },
        "values": {
            "price": {
                "sum": 38
            }
        }
    }, {
        "keys": {
            "color": "red"
        },
        "values": {
            "price": {
                "sum": 10
            }
        }
    }, {
        "keys": {
            "city": "New York",
            "color": "blue"
        },
        "values": {
            "price": {
                "sum": 20
            }
        }
    }, {
        "keys": {
            "city": "Toronto",
            "color": "blue"
        },
        "values": {
            "price": {
                "sum": 18
            }
        }
    }, {
        "keys": {
            "city": "Toronto",
            "color": "red"
        },
        "values": {
            "price": {
                "sum": 10
            }
        }
    }]
}
```

### 2.4.5. Example with exclude members filter
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "filter": [{
            "field": "city",
            "exclude": ["New York", "Montreal"]
        }],
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "city",
                    "type": "string"
                }]
            }
        }
    }
}
```
**Response**
```
Format is the same as above
```

### 2.4.6. Example with include/exclude members filter on several fields
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "filter": [{
                "field": {
                    "field": "color",
                    "type": "string"
                },
                "include": ["blue"]
            },
            {
                "field": {
                    "field": "city",
                    "type": "string"
                },
                "exclude": ["New York", "Montreal"]
            }
        ],
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "city",
                    "type": "string"
                }]
            }
        }
    }
}
```
**Response**
```
Format is the same as above
```

### 2.4.7. Example with a conditional filter on labels for `string` field
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "filter": [{
            "field": {
                "field": "city",
                "type": "string"
            },
            "query": {
                "begin": "toro"
            }
        }],
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "city",
                    "type": "string"
                }]
            }
        }
    }
}
```
**Response**
```
Format is the same as above
```

### 2.4.8. Example with a conditional filter on labels for `number` field
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "filter": [{
            "field": {
                "field": "quantity",
                "type": "number"
            },
            "query": {
                "greater": 2
            }
        }],
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "quantity",
                    "type": "number"
                }]
            }
        }
    }
}
```
**Response**
```
Format is the same as above
```

### 2.4.9. Example with a conditional filter on dates for `date` field
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "filter": [{
            "field": {
                "field": "order_date",
                "type": "date"
            },
            "query": {
                "equal": 1564617600000
            }
        }],
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "order_date",
                    "type": "date"
                }]
            }
        }
    }
}
```
**Response**
```
Format is the same as above
```

### 2.4.10. Example with a conditional filter on values
**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "filter": [{
            "field": {
                "field": "city",
                "type": "string"
            },
            "query": {
                "top": 3
            },
            "value": {
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }
        }],
        "aggs": {
            "values": [{
                "func": "sum",
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }],
            "by": {
                "rows": [{
                    "field": "city",
                    "type": "string"
                }]
            }
        }
    }
}
```
**Response**
```
Format is the same as above
```

## 2.5. `/select` request for flat table

**Request**
```typescript
{
    "type": "select"
    "index": string,
    "query": {
        "fields": FieldObject[],
        "filter"[]: {
            "field": FieldObject,
            "include": string[] | number[],
            "exclude": string[] | number[],
            "query": {
                (condition): string | number | string[] | number[]
            },
            "value": {
                "field": FieldObject,
                "func": string
            }
        },
        "aggs": {
            "values"[]: {
                "field": FieldObject,
                "func": string
            }
        }
    },
    "page": number
}
```
| Parameters                | Description                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `query`                   | `Object`<br> Query object.                                                                                                                                                                                                                                                                                                                                       |
| `query.fields`            | [`FieldObject`](#fieldobject)`[]`<br> Array of fields (columns) to include in the response.                                                                                                                                                                                                                                                                      |
| `query.filter`            | `Array` *optional*<br> See [`query.filter`](#query-filter).                                                                                                                                                                                                                                                                                                      |
| `query.aggs`              | `Array` *optional*<br> Query column totals.                                                                                                                                                                                                                                                                                                                      |
| `query.aggs.values`       | `Array`<br> Columns to aggregate totals for.<br> Fields that have at least one supported aggregation defined in the schema can be selected for this part of the query.                                                                                                                                                                                           |
| `query.aggs.values.field` | [`FieldObject`](#fieldobject)                                                                                                                                                                                                                                                                                                                                    |
| `query.aggs.values.func`  | `string`<br> Aggregation function. Supported values include: `"sum"`, `"count"`, `"distinctcount"`, `"average"`, `"median"`, `"product"`, `"min"`, `"max"`, `"percent"`, `"percentofcolumn"`, `"percentofrow"`, `"index"`, `"stdevp"`, `"stdevs"`, `"none"`. For each field the list of supported aggregations is defined in the response to the fields request. |
| `page`                    | `number`<br> Page number. See [`page`](#p-page).                                                                                                                                                                                                                                                                                                                 |

**Response**
```typescript
{
    "fields"[]: {
        "field": string
    },
    "hits"[]: [
        (index): string | number
    ],
    "aggs"[]: {
        "values": {
            (field): {
                (func): number
            }
        }
    },
    "page": number,
    "pageTotal": number
}
```
| Parameters                   | Description                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| `fields`                     | `Array`<br> Array of fields (columns) included in the response.                       |
| `fields.field`               | `string`<br> Field's unique name.                                                     |
| `hits`                       | `Array`<br> Two-dimensional array that contains data.                                 |
| `hits[]`                     | `[(index): string \| number]`<br> ***(index)*** - field (column) index.<br> Data row. |
| `aggs`                       | `Array` *optional*<br> Column totals.                                                 |
| `aggs.values`                | `Object`<br> Numeric values that are calculated for column totals.                    |
| `aggs.values.(field)`        | `Object`<br> ***(field)*** - field's unique name.                                     |
| `aggs.values.(field).(func)` | `number`<br> ***(func)*** - aggregation function.<br> Result of the calculation.      |
| `page`                       | `number` *optional*<br> Current page number. See [`page`](#p-page-res).               |
| `pageTotal`                  | `number` *optional*<br> Total number of pages. See [`pageTotal`](#p-page-total-res).  |

### 2.5.1. Example

**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "fields": [
            {
                "field": "country",
                "type": "string"
            },
            {
                "field": "city",
                "type": "string"
            },
            {
                "field": "price",
                "type": "number"
            },
            {
                "field": "quantity",
                "type": "number"
            }
        ],
        "aggs": {
            "values": [{
                "func": "sum", 
                "field": {
                    "field": "price",
                    "type": "number"
                }
            }, {
                "func": "sum", 
                "field": {
                    "field": "quantity",
                    "type": "number"
                }
            }]
        }
    },
    "page": 0
}
```
**Response**
```json
{
    "fields": [
        { "field": "country" },
        { "field": "city" },
        { "field": "price" },
        { "field": "quantity" }
    ],
    "hits": [
        ["Canada", "Toronto", 53, 2],
        ["...", "...", 1, 1]
    ],
    "aggs": [{
        "values": {
            "price": {
                "sum": 123
            },
            "quantity": {
                "sum": 5
            }
        }
    }]
}
```

## 2.6. `/select` request for drill-through view

**Request**
```typescript
{
    "type": "select"
    "index": string,
    "query": {
        "fields": FieldObject[],
        "filter"[]: {
            "field": FieldObject,
            "include": string[] | number[],
            "exclude": string[] | number[],
            "query": {
                (condition): string | number | string[] | number[]
            },
            "value": {
                "field": FieldObject,
                "func": string
            }
        },
        "limit": number
    },
    "page": number
}
```
| Parameters     | Description                                                                                                                        |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `query`        | `Object`<br> Query object.                                                                                                         |
| `query.fields` | [`FieldObject`](#fieldobject)`[]`<br> Array of fields (columns) to include in the response.                                        |
| `query.filter` | `Array`<br> See [`query.filter`](#query-filter).                                                                                   |
| `query.limit`  | `number`<br> The maximum number of records that should be included in the response. Сonfigurable on the client. Default is `1000`. |
| `page`         | `number`<br> Page number. See [`page`](#p-page).                                                                                   |

**Response**
```typescript
{
    "fields"[]: {
        "field": string
    },
    "hits"[]: [
        (index): string | number
    ],
    "page": number,
    "pageTotal": number
}
```
| Parameters     | Description                                                                           |
| -------------- | ------------------------------------------------------------------------------------- |
| `fields`       | `Array`<br> Array of fields (columns) included in the response.                       |
| `fields.field` | `string`<br> Field's unique name.                                                     |
| `hits`         | `Array`<br> Two-dimensional array that contains data.                                 |
| `hits[]`       | `[(index): string \| number]`<br> ***(index)*** - field (column) index.<br> Data row. |
| `page`         | `number` *optional*<br> Current page number. See [`page`](#p-page-res).               |
| `pageTotal`    | `number` *optional*<br> Total number of pages. See [`pageTotal`](#p-page-res).        |

### 2.6.1. Example

**Request**
```json
{
    "index": "data-set-123",
    "type": "select",
    "query": {
        "fields": [
            {
                "field": "country",
                "type": "string"
            },
            {
                "field": "city",
                "type": "string"
            },
            {
                "field": "price",
                "type": "number"
            },
            {
                "field": "quantity",
                "type": "number"
            }
        ],
        "filter": {
            "field": {
                "field": "country",
                "type": "string"
            }, 
            "include": ["Canada"]
        },
        "limit": 1000
    },
    "page": 0
}
```
**Response**
```json
{
    "fields": [
        { "field": "country" },
        { "field": "city" },
        { "field": "price" },
        { "field": "quantity" }
    ],
    "hits": [
        ["Canada", "Toronto", 53, 2],
        ["Canada", "...", 1, 1]
    ]
}
```
