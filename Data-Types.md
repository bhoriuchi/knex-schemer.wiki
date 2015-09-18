| <h4>❁ Description</h4> |
| :--- |
| <br>***Data Types*** are taken directly from [`Knex.js`](http://knexjs.org/) and are used in conjunction with [`Column Options`](https://github.com/bhoriuchi/knex-schemer/wiki/Column-Options) to define a database column using [`KSDF`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schemer-Definition-Format#-syntax). Types are values for the `type` parameter of a [`Column`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schemer-Definition-Format#-column-syntax) and each associated option is its own (`parameter` : `value`) pair. Each type is supplied as a [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) and a [`Column`](https://github.com/bhoriuchi/knex-schemer/wiki/Knex-Schemer-Definition-Format#-column-syntax) can only have one type.<br><br> |
| <h4>❁ Types</h4> |
| <br><table><tr><td>**Type** [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)</td><td>**Options**</td></tr><tr><td>`bigInteger`</td><td>&nbsp;</td></tr><tr><td>`boolean`</td><td>&nbsp;</td></tr><tr><td>`binary`</td><td>`length`: [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)</td></tr><tr><td>`date`</td><td>&nbsp;</td></tr><tr><td>`dateTime`</td><td>&nbsp;</td></tr><tr><td>`decimal`</td><td>`precision`: [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)<br>`scale`: [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)</td></tr><tr><td>`float`</td><td>`precision`: [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)<br>`scale`: [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)</td></tr><tr><td>`integer`</td><td>`unsigned`: [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)</td></tr><tr><td>`json`</td><td>`jsonb`: [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)</td></tr><tr><td>`string`</td><td>`size`: [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)</td></tr><tr><td>`text`</td><td>`textType`: `"text"` &#124; `"mediumtext"` &#124; `"longtext"`</td></tr><tr><td>`time`</td><td>&nbsp;</td></tr><tr><td>`timestamp`</td><td>`standard`: `???`</td></tr><tr><td>`uuid`</td><td>&nbsp;</td></tr><tr><td></td><td></td></tr></table><br> |
| <h4>❁ Examples</h4> |
<h5>☴ Basic Table Schema Example</h5>
A schema for a student that uses types with and without options
```js
var schema = {
    student: {
        id: {
            type: 'integer'
        }
        name: {
            type: 'string',
            size: 64
        },
        biography: {
            type: 'text',
            textType: 'longtext'
        },
        gpa: {
            type: 'float',
            percision: 3,
            scale: 2
        }
    }
};
```