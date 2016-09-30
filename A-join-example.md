## Compose one-to-many relationship between Coast and Rappers

... and vice versa

```javascript

let Rapper;

Promise = require('bluebird');
const r = require('rethinkdb');

const Traits = require('rethinkdb-traits')({
    db: 'test',
    host: 'localhost',
    user: 'test',
    password: ''
});

const mapNewVals = function (rql) {

    return rql('changes').map(function (change) {

        return change('new_val');
    });
};

Promise.all([

    Traits.create('coasts',{
        traits: {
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
            create: [mapNewVals],
            withRappers: [
                function (result) {
                    return result.coerceTo('array')
                } 
            ]
        }
    }),

    Traits.create('rappers', {
        traits: {
            // Will be accessible thru Rapper.withGroup()
            withCoast: function (rql) {

                return rql.map(function (rapper) {

                    return rapper.merge({
                        coast: r.table('coasts')
                            .getAll(rapper('coastId'))
                            .without('id')
                            .coerceTo('array')
                    }).without('coastId')
                });
            }
        },
        after: {
            create: [mapNewVals],
            withCoast: function (res) {
                return res.coerceTo('array');
            }
        }
    },{
        indexes: {
            coastId: {}
        }
    })
]).then( (promises) => {

    const [ Coast, Rapper ] = promises;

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