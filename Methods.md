# Methods
---

**.sync(** *schema* **)**
<br>
Creates tables based on the the defined schema if they do not exist. If a table does exist, the actual columns in the database will be added or dropped based on the schema definition

Currently the sync function creates tables that do not exist. If the table does exist it will first drop any columns that do not exist in the schema definition and add any that do not exist in the current table. In the future, the sync method will also update the column's type and attributes. Re-ordering columns is not currently on the road map since not all database platforms have a clean method.

<br>
**.syncTable(** *tableName*, *tableSchema* **)**
<br>
Creates or updates a single table. Returns a promise object

<br>
**.drop(** *schema* **)**
<br>
Drops all tables in the schema definition. Returns a promise object

<br>
**.dropTable(** *tableName* **)**
<br>
Drops a single table. Returns a promise object

<br>
**.load(** *data*, *schema* **)**
<br>
Inserts data into the database. Returns a promise object

<br>
**.convert(** *data*, *schema* **)**
<br>
Converts data to a format that is usable by the load function using the schema definition. Not necessary if data has been formatted correctly. Returns an object containing all of the data to load correctly formatted

<br>
**.convertAndLoad(** *data*, *schema* **)**
<br>
Combines the convert and load functions into a single call. Returns a promise object

<br>
**.util.getPrimaryKeys(** *tableSchema* **)**
<br>
Gets the primary keys for a table

<br>
**.util.checkSchema(** *data* , *tableSchema* **)**
<br>
Verifies that all required fields have been entered
