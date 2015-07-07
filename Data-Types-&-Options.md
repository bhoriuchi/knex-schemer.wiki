# Data Types & Options
---
Data types are taken directly from [knex.js](http://knexjs.org/) Please familiarize yourself with valid combinations of types and options as **knex-schemer will not validate the schema supplied to it**.

When specifying a type the parameter type: &lt;data type&gt; should be specified along with any additional options and their values

<table>
  <thead>
    <th>type</th>
    <th>options</th>
  </thead>
  <tbody>

    <tr>
      <td>integer</td>
      <td>unassigned: [true | false]</td>
    </tr>

    <tr>
      <td>bigInteger</td>
      <td></td>
    </tr>

    <tr>
      <td>string</td>
      <td>size: &lt;integer&gt;</td>
    </tr>

    <tr>
      <td>text</td>
      <td>textType: [text | mediumtext | longtext]</td>
    </tr>

    <tr>
      <td>float</td>
      <td>
        precision: &lt;integer&gt;
        <br>
        scale: &lt;integer&gt;
      </td>
    </tr>

    <tr>
      <td>decimal</td>
      <td>
        precision: &lt;integer&gt;
        <br>
        scale: &lt;integer&gt;
      </td>
    </tr>

    <tr>
      <td>boolean</td>
      <td></td>
    </tr>

    <tr>
      <td>date</td>
      <td></td>
    </tr>


    <tr>
      <td>dateTime</td>
      <td></td>
    </tr>

    <tr>
      <td>time</td>
      <td></td>
    </tr>

    <tr>
      <td>timestamp</td>
      <td>standard: &lt;a timestamp standard&gt;</td>
    </tr>

    <tr>
      <td>binary</td>
      <td>length: &lt;integer&gt;</td>
    </tr>

    <tr>
      <td>json</td>
      <td>jsonb: [true | false]</td>
    </tr>

    <tr>
      <td>uuid</td>
      <td></td>
    </tr>

  </tbody>
</table>

---
##### Non-Type Options
<table>
  <thead>
    <th>option</th>
    <th>values</th>
    <th>sub-option</th>
  </thead>
  <tbody>

    <tr>
      <td>index</td>
      <td>true | false</td>
      <td>
        indexName: &lt;index name&gt;
        <br>
        indexType: &lt;index type&gt;
      </td>
    </tr>

    <tr>
      <td>primary</td>
      <td>true | false</td>
      <td></td>
    </tr>

    <tr>
      <td>unique</td>
      <td>true | false</td>
      <td></td>
    </tr>

    <tr>
      <td>references</td>
      <td>column</td>
      <td></td>
    </tr>

    <tr>
      <td>inTable</td>
      <td>table</td>
      <td></td>
    </tr>

    <tr>
      <td>onDelete</td>
      <td>command</td>
      <td></td>
    </tr>
    <tr>
      <td>onUpdate</td>
      <td>command</td>
      <td></td>
    </tr>

    <tr>
      <td>defaultTo</td>
      <td>default value</td>
      <td></td>
    </tr>

    <tr>
      <td>nullable</td>
      <td>true | false</td>
      <td></td>
    </tr>

    <tr>
      <td>first</td>
      <td>true | false</td>
      <td></td>
    </tr>

    <tr>
      <td>after</td>
      <td>column</td>
      <td></td>
    </tr>

    <tr>
      <td>comment</td>
      <td>comment</td>
      <td></td>
    </tr>

  </tbody>
</table>

---
##### Example of some type and option combinations
```js
// the id field has a type of integer and 2 additional options
// set for auto-increment and primary key
// the name field is type string with a size option set to 
// 50 which means the maximum length of text that the name 
// column will hold is 50 characters
var schema = {
  user: {
    id: {type: 'integer', primary: true, increments: true},
    name: {type: 'string', size: 50}
  }
};
```
---
##### Ignorable options
See [Ignoring](https://github.com/bhoriuchi/knex-schemer/wiki/Ignoring)