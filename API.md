| API  |
| :--- |
| <h4>.convert( )</h4> |
|  |
**Description**<br>Attempt to convert data to be compatible with the schema definition  |
| <br>**.convert(** `data`, `schema` **)** |
| *`Parameters`*<br>**`data`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Data to analyze.<br> **`schema`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Schema definition.<br> <br>*`Returns`*: [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) Converted data. |
| <h4>.loadData( )</h4> |
|  |
**Description**<br>Load data into the database  |
| <br>**.loadData(** `data`, `schema`, `transaction` **)** |
| *`Parameters`*<br>**`data`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Data to load.<br> **`schema`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Schema definition.<br> [**`transaction`**] [`Transaction`](http://knexjs.org/#Transactions)<br>&nbsp;&nbsp;&nbsp;&nbsp;Knex.js transaction.<br> <br>*`Returns`*: [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) |
| <h4>.convertAndLoad( )</h4> |
|  |
**Description**<br>Convert and load the data in one method call  |
| <br>**.convertAndLoad(** `data`, `schema`, `transaction` **)** |
| *`Parameters`*<br>**`data`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Data to load.<br> **`schema`** [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<br>&nbsp;&nbsp;&nbsp;&nbsp;Schema definition.<br> [**`transaction`**] [`Transaction`](http://knexjs.org/#Transactions)<br>&nbsp;&nbsp;&nbsp;&nbsp;Knex.js transaction.<br> <br>*`Returns`*: [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) |

