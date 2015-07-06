# Ignoring
---
Ignoring is used to provide extensibility to the schema definition. One use case of this is when using [bookshelf-factory](https://github.com/bhoriuchi/bookshelf-factory) to create [bookshelf.js](http://bookshelfjs.org/) models with relationships.

A column can be ignored by adding one of the ignorable attributes to the column's definition, or by prefixing the columns name with an underscore "_"

---
##### Ignorable Attributes

* **ignore**: *true*
* **hasOne**: *"table/model name"*
* **hasMany**: *"table/model name"*
* **belongsTo**: *"table/model name"*
* **belongsToMany**: *"table/model name"*
* **extendProto**: *object containing [bookshelf.js](http://bookshelfjs.org/) prototype extension*
* **extendClass**: *object containing [bookshelf.js](http://bookshelfjs.org/) class extension*

---
##### Example
```js
// columns email, note, _hello, and idAttribute will all be ignored
var schema = {
  user: {
    id: {type: c.type.integer, primary: true, increments: true},
    name: {type: c.type.string, size: 255},
    username: {type: c.type.string, size: 100},
    password: { type: c.type.string, size: 255 },
    email: { hasMany: true, table: 'email' },
    note: {ignore: true},
    _hello: {
      invoke: function() {
        return 'Hello!';
      }
    },
    idAttribute: {
      extendProto: function() {
        return 'id';
      }
    }
  }
};
```
