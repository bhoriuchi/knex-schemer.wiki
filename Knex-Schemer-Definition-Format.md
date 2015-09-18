| <h4>❁ Description</h4> |
| :--- |
| <br>***Knex-Schemer Definition Format*** or [`KSDF`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schemer-Definition-Format#-syntax) is a standard format for defining a relational database schema in [`JSON`](http://json.org/) that can be extended to provide non-database specific data/configuration, and ultimately consumed by [`knex-schemer`](https://github.com/bhoriuchi/knex-schemer) to create and manage a database schema via [`Knex.js`](http://knexjs.org/).<br><br>*Related documentation: [`Data Types`](https://github.com/bhoriuchi/knex-schemer/wiki/Data-Types) and [`Column Options`](https://github.com/bhoriuchi/knex-schemer/wiki/Column-Options)*<br><br> |
| <h4>❁ Notation</h4> |
| <br>The following notations are used to document syntax where language is insufficient<br><br><table><tr><td><b>Notation</b></td><td><b>Description</b></td></tr><tr><td>...</td><td>one or more, *not an array* </td></tr><tr><td>_</td><td>as a prefix to a field name indicates the field is an extension and its name must be prefixed with an underscore</td></tr><tr><td>(optional)</td><td>not required</td></tr></table><br> |
| <h4>❁ Syntax</h4> |
| |
| <h5>☴ Schema Syntax</h5> |
| <br>{<br>&nbsp; &nbsp; tableName: *[`JSON Object`](http://json.org/) of [`Table`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schemer-Definition-Format#-table-syntax)* ...,<br>}<br><br> |
| <h5>☴ Table Syntax</h5> |
| <br>{<br>&nbsp; &nbsp; columnName: *[`JSON Object`](http://json.org/) of [`Column`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schemer-Definition-Format#-column-syntax)* ...,<br>&nbsp; &nbsp; _extensionName: *[`JSON Object`](http://json.org/) (optional)* ...,<br>}<br><br> |
| <h5>☴ Column Syntax</h5> |
| <br>{<br>&nbsp; &nbsp; type: *[`DataType`](https://github.com/bhoriuchi/knex-schemer/wiki/Data-Types)* *(optional)*,<br>&nbsp; &nbsp; option: *[`ColumnOption`](https://github.com/bhoriuchi/knex-schemer/wiki/Column-Options) (optional)* ...,<br>&nbsp;&nbsp;&nbsp;&nbsp;extension: [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) *(optional)* ...,<br>}<br><br> |
| <h4>❁ Examples</h4> |

<h5>☴ Basic Example</h5>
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

Creates Table(s)

| `user` | id   | name | username | passwordHash | email | location |
| :-------- | :--- | :----- | :----------- | :---------------- | :----- | :-------- |
| **type** | `INT(10)` | `VARCHAR(255)` | `VARCHAR(32)` | `VARCHAR(255)` | `VARCHAR(255)` | `INT(10)` |
| **options** | `PrimaryKey`,<br>`NotNULL`,<br>`Unsigned`,<br>`AutoIncrement` | `NotNULL` | `NotNULL`,<br>`Unique` | `NotNULL` | `NotNULL` |  |

<br>

| `location`  | id   | name |
| :-------- | :--- | :----- |
| **type** | `INT(10)` | `VARCHAR(255)` |
| **options** | `PrimaryKey`,<br>`NotNULL`,<br>`Unsigned`,<br>`AutoIncrement` | `NotNULL` | 

<br>

<h5>☴ Extended Schema Example</h5>
Shows a table schema that has been extended to work with [`dreamcatcher.js`](https://github.com/bhoriuchi/dreamcatcher) which looks for a `_rest` field
```js
var schema = {
    location: {
        id: {
            type: 'integer',
            primary: true,
            increments: true
        }
        name: {
            type: 'string'
        }
    },
    _rest : {
        auth: function(req, res, next) {
            // authentication code
        },
        methods: {
            HEAD: {}
            GET: {},
            POST: {},
            PUT: {},
            DELETE: {}
        }
    }
}
```

Creates Table(s)

| `location`  | id   | name |
| :-------- | :--- | :----- |
| **type** | `INT(10)` | `VARCHAR(255)` |
| **options** | `PrimaryKey`,<br>`NotNULL`,<br>`Unsigned`,<br>`AutoIncrement` | `NotNULL` | 