| <h4>❁ Description</h4> |
| :--- |
| <br>*Knex Schema Definition Format* or [`KSDF`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schema-Definition-Format#-syntax) is a standard format for defining relational database schema in [`JSON`](http://json.org/) that can be extended to provide non-database specific configuration.<br><br> |
| <h4>❁ Notation</h4> |
| <br>The following notations are used to document syntax where code is insufficient<br><br><table><tr><td><b>Notation</b></td><td><b>Description</b></td></tr><tr><td>...</td><td>one or more, *not an array* </td></tr><tr><td>_</td><td>as a prefix to a field name indicates the field is an extension and its name must be prefixed with an underscore</td></tr><tr><td>(optional)</td><td>not required</td></tr></table><br> |
| <h4>❁ Syntax</h4> |
| |
| <h5>☴ Schema Syntax</h5> |
| <br>{<br>&nbsp; &nbsp; tableName: *[`JSON Object`](http://json.org/) of [`Table`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schema-Definition-Format#-table-syntax)* ...,<br>}<br><br> |
| <h5>☴ Table Syntax</h5> |
| <br>{<br>&nbsp; &nbsp; columnName: *[`JSON Object`](http://json.org/) of [`Column`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schema-Definition-Format#-column-syntax)* ...,<br>&nbsp; &nbsp; _extensionName: *[`JSON Object`](http://json.org/) (optional)* ...,<br>}<br><br> |
| <h5>☴ Column Syntax</h5> |
| <br>{<br>&nbsp; &nbsp; type: *[`DataType`](https://github.com/bhoriuchi/knex-schemer/wiki/Data-Types)* *(optional)*,<br>&nbsp; &nbsp; option: *[`ColumnOption`](https://github.com/bhoriuchi/knex-schemer/wiki/Column-Options) (optional)* ...,<br>&nbsp;&nbsp;&nbsp;&nbsp;extension: [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) *(optional)* ...,<br>}<br><br> |
| |

### ❁ Basic Example
A simple schema with user and location tables
```js
var schema = {
    user: {
        id: {
            type: 'integer',
            primary: true,
            increments: true
        }
        name: {
            type: 'string'
        },
        username: {
            type: 'string',
            size: 32,
            unique: true
        },
        passwordHash: {
            type: 'string'
        },
        email: {
            type: 'string'
        },
        location_id: {
            type: 'integer',
            nullable: true
        }
    },
    location: {
        id: {
            type: 'integer',
            primary: true,
            increments: true
        }
        name: {
            type: 'string'
        }
    }
}
```

Creates Tables

| `user` | id   | name | username | passwordHash | email | location |
| :-------- | :--- | :----- | :----------- | :---------------- | :----- | :-------- |
| **type** | `INT(10)` | `VARCHAR(255)` | `VARCHAR(32)` | `VARCHAR(255)` | `VARCHAR(255)` | `INT(10)` |
| **options** | `PrimaryKey`,<br>`NotNULL`,<br>`Unsigned`,<br>`AutoIncrement` | `NotNULL` | `NotNULL`,<br>`Unique` | `NotNULL` | `NotNULL` |  |

<br>

| `location`  | id   | name |
| :-------- | :--- | :----- |
| **type** | `INT(10)` | `VARCHAR(255)` |
| **options** | `PrimaryKey`,<br>`NotNULL`,<br>`Unsigned`,<br>`AutoIncrement` | `NotNULL` | 