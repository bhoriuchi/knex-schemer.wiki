| <h4>Description</h4> |
|:--|
| <br>*Knex Schema Definition Format* or [`KSDF`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schema-Definition-Format) is a standard format for defining relational database schema in [`JSON`](http://json.org/) that can be extended to provide non-database specific configuration.<br><br> |
| <h4>Documentation Notation Used</h4> |
| <br><table><tr><td><b>Notation</b></td><td><b>Description</b></td></tr><tr><td>...</td><td>One or more, not an array </td></tr><tr><td>(optional)</td><td>not required</td></tr></table><br> |
| <h4>Schema Syntax</h4> |
| <br>{<br>&nbsp; &nbsp; tableName: *[`JSON Object`](http://json.org/) of [`Table`]()* ...,<br>}<br><br> |
| <h4>Table Syntax</h4> |
| <br>{<br>&nbsp; &nbsp; columnName: *[`JSON Object`](http://json.org/) of [`Column`]()* ...,<br>&nbsp; &nbsp; _extensionName: *[`JSON Object`](http://json.org/) (optional)* ...,<br>}<br><br> |
| <h4>Column Syntax</h4> |
| <br>{<br>&nbsp; &nbsp; type: *[`DataType`](http://json.org/)* *(optional)*,<br>&nbsp; &nbsp; option: *[`ColumnOption`](http://json.org/) (optional)* ...,<br>&nbsp;&nbsp;&nbsp;&nbsp;extension: [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) *(optional)* ...,<br>}<br><br> |