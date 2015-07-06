# Schema Definition
---
knex-schemer uses the schema definition to create/sync/delete tables in the database. The schema definition is a simple JavaScript object in JSON format. Each key in the parent object defines a table name and its property is an object that defines that tables columns. Each column object then defines how that column should be built. 

Column definitions can contain ignore attributes that are used to bypass the creation of the column when using the column as a relationship or other extensible property. 

**Any column that is not ignorable requires a type attribute**

---
##### Format
```js
var schema = {
    <table 1 name>: {
        <column 1 name>: { <attribute>: <value>, [additional column attributes] },
        <column 2 name>: { <attribute>: <value>, [additional column attributes] },
        ...
    },
    <table 2 name>: {
        <column 1 name>: { <attribute>: <value>, [additional column attributes] },
        <column 2 name>: { <attribute>: <value>, [additional column attributes] },
        ...
    },
    ...
};
```

---
##### Example
```js
// use the constants module for type values
var c = schemer.constants;

// define the schema for a user with multiple email addresses
var schema = {
  user: {
    id: {type: c.type.integer, primary: true, increments: true},
    name: {type: c.type.string, size: 255},
    username: {type: c.type.string, size: 100},
    password: {type: c.type.string, size: 255}
  },
  email: {
    id: {type: c.type.integer, primary: true, increments: true},
    address: {type: c.type.string, size:255}

  },
  email_user: {
    email_id: {type: c.type.integer, primary: true},
    user_id: {type: c.type.integer, primary: true}
  }
};
```