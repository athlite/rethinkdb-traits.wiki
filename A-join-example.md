## Compose one-to-many relationship between Coast and Rappers

A model: Coast. ie. ./models/coast.js

```javascript
const r = require('rethinkdb');

const Coast = {
    traits: {
        // will be accessible thru Coast.withRappers()
        withRappers: function(rql) {
            return rql.merge(function (coast) {
                return coast.merge({
                    rappers: r.table('rappers')
                        .getAll(coast('id'), { index: 'coastId' })
                        .coerceTo('array')
                });
            })
        }
    },
    after: {
        create: [
            function(rql){
                return rql('changes').map(function (change) {

                    return change('new_val');
                });
            }
        ],
        withRappers: [
            function (result) {
                return result.coerceTo('array')
            } 
        ]
    }
};

module.exports = function (Traits) {

    return Traits.create('coasts', Coast);
};
```
Another model: Rapper. ./models/rapper.js

```javascript
const r = require('rethinkdb');
const mergeCoast = function (rql) {

    return rql.map(function (rapper) {

        return rapper.merge({
            coast: r.table('coasts')
                .getAll(rapper('coastId'))
                .without('id')
                .coerceTo('array')
            }).without('coastId')
        });
};

const Rapper = {
    traits: {
        byNameWithCoast: function (rql, name) {
            return rql.getAll(name, { index: 'name' });
        },
        // Will be accessible thru Rapper.withGroup()
        withCoast: function (rql) {

            // do everything in before action
            return rql;
        }
    },
    before: {
        'withCoast': [mergeCoast]
    },
    after: {
        'byNameWithCoast': [
            mergeCoast,
            function (result) {

                return result(0);
            }
        ],
        create: [
            function (rql) {

                return rql('changes').map(function (change) {

                    return change('new_val');
                });
            }
        ],
        withCoast: [
            function (res) {
                return res.coerceTo('array');
            }
        ]
    }
};

const indexes = {
    coastId: {},
    name: {}
};

module.exports = function (Traits) {

    return Traits.create('rappers', Rapper, { indexes });
};

```

```javascript

Promise = require('bluebird');
const r = require('rethinkdb');

const Traits = require('rethinkdb-traits')({
    db: 'test',
    host: 'localhost',
    user: 'test',
    password: ''
});


Promise.all([
    require('./models/coast')(Traits),
    require('./models/rapper')(Traits)
]).then( (models) => {

    const [ Coast, Rapper ] = models;

    return Coast.create([
        {
            name: 'West Coast'
        },
        {
            name: 'East Coast'
        }
    ], { returnChanges: true })
    .then( (coasts) => {

        const [westCoast,eastCoast] = coasts;

        return Rapper.create([{
            name: 'Biggie Smalls',
            coastId: eastCoast.id
        },{
            name: 'Tupac',
            coastId: westCoast.id
        },{
            name: 'Method Man',
            coastId: eastCoast.id
        }], { returnChanges: true });
    })
    .then( (res) => {

        // This is it!
        // A reusable function!
        return Coast.withRappers();
    })
    .then( (coasts) => {

        // coasts will be joined with rappers
        console.log(JSON.stringify(coasts,null,4));

        // clean it up
        return Promise.all([Rapper.delete(),Coast.delete()]);
    })
    .then( (promises) => {

        return Traits.close();
    }).catch( (err) => {

        console.log(err);
        Traits.close();
    })
});
```

This will yield

```json
[
    {
        "id": "c55643b3-36ab-4fc0-b15b-d1c338fe2e55",
        "name": "East Coast",
        "rappers": [
            {
                "coastId": "c55643b3-36ab-4fc0-b15b-d1c338fe2e55",
                "id": "781687dc-2d85-461e-86f4-2d272e2b19f4",
                "name": "Biggie Smalls"
            },
            {
                "coastId": "c55643b3-36ab-4fc0-b15b-d1c338fe2e55",
                "id": "f30048ae-f405-4c6f-8991-3e324139d04e",
                "name": "Method Man"
            }
        ]
    },
    {
        "id": "de960a2f-5a68-4256-ab0f-5eae6fb7dcbb",
        "name": "West Coast",
        "rappers": [
            {
                "coastId": "de960a2f-5a68-4256-ab0f-5eae6fb7dcbb",
                "id": "cac438e0-f5d8-4375-936f-3a5bfbdf07b7",
                "name": "Tupac"
            }
        ]
    }
]
```

```js
Rapper.byNameWithCoast('Method Man')
.then( (rapper) => {

    console.assert(rapper.name === 'Method Man');
    console.log(JSON.stringify(rapper,null,4));
})
```
yields
```json
{
    "coast": [
        {
            "name": "East Coast"
        }
    ],
    "id": "5c6a3083-9230-4a7c-a809-32143dfe49fc",
    "name": "Method Man"
}
```