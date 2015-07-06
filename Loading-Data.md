# Loading Data
---
Data can be loaded using the load function. It is recommended that you first run your data through the convert function and use the output of that function to insert the data or the combined convertAndLoad function

##### Load Data Format
```js
var data = {
    <table 1 name>: [
        {
            <Row 1 column 1 name>: <Row 1 column 1 data>,
            <Row 1 column 2 name>: <Row 1 column 2 data>,
            ...
        },
        {
            <Row 2 column 1 name>: <Row 2 column 1 data>,
            <Row 2 column 2 name>: <Row 2 column 2 data>,
            ...
        },
        ...
    ],
    <table 2 name>: [
        ...
    ],
    ...
};
```

##### Example
```js
var schemer = require('knex-schemer')(knex);
var c       = schemer.constants;

// schema definition
var schema = {

	user: {
		id: {type: c.type.integer, primary: true, increments: true},
		name: {type: c.type.string, size: 255},
		username: {type: c.type.string, size: 100},
		email: {type: c.type.string, size: 200}
	},
	credential: {
		id: {type: c.type.integer, primary: true, increments: true},
		name: {type: c.type.string, size: 255},
		username: {type: c.type.string, size: 100},
		encryptedKey: {type: c.type.string, size: 255}
	}
};

// data to load
var data = {
    user: [
        {
            id: 1,
            name: 'Jack Shepard',
            username: 'jshepard',
            email: 'thechosenone@theisland.org'
        },
        {
            id: 2,
            name: 'Kate Austen',
            username: 'kausten',
            email: 'kateplusfate@theisland.org'
        }
    ],
    credential: [
        {
            id: 1,
            name: 'swan',
            username: 'operator',
            encryptedKey: '4815162342'
        }
    ]
};


// drop all tables
schemer.drop(schema).then(function() {

    // create or update all tables
    return schemer.sync(schema).then(function() {
	    
        // convert and load the data
        return schemer.convertAndLoad(data, schema).then(function() {
            // post load operations
        });
    });
});


```