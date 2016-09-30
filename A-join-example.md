## Compose one-to-many relationship between Group and Rapper

```javascript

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

    Traits.create('groups',{
        traits: {
            // Group.withRappers()
            withRappers: function(rql) {
                return rql.merge(function (group) {
                    return group.merge({
                        rappers: r.table('rappers')
                            .getAll(group('id'), { index: 'groupId' })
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
            withGroup: function (rql) {

                return rql.map(function (rapper) {

                    return rapper.merge({
                        group: r.table('groups')
                            .getAll(rapper('groupId'))
                            .without('id')
                            .coerceTo('array')
                    }).without('groupId')
                });
            }
        },
        after: {
            create: [mapNewVals],
            withGroup: function (res) {
                return res.coerceTo('array');
            }
        }
    },{
        indexes: {
            groupId: {}
        }
    })
]).then( (promises) => {

    const [ Group, Rapper ] = promises;

    return Group.create([
        {
            name: 'West Coast'
        },
        {
            name: 'East Coast'
        }
    ], { returnChanges: true })
    .then( (groups) => {

        const [westCoast,eastCoast] = groups;

        return Rapper.create([{
            name: 'Biggie Smalls',
            groupId: eastCoast.id
        },{
            name: 'Tupac',
            groupId: westCoast.id
        },{
            name: 'Method Man',
            groupId: eastCoast.id
        }], { returnChanges: true });
    })
    .then( (res) => {

        // This is it!
        // A reusable function!
        return Group.withRappers();
    })
    .then( (groups) => {

        // groups will be joined with rappers
        console.log(JSON.stringify(groups,null,4));

        // clean it up
        return Promise.all([Rapper.delete(),Group.delete()]);
    })
    .then( (promises) => {

        return Traits.close();
    }).catch( (err) => {

        console.log(err);
        Traits.close();
    })
});
```

This will yield these results
```json
[
    {
        "id": "4e714e75-5d93-4cc1-8677-d5e3c5b52de9",
        "name": "East Coast",
        "rappers": [
            {
                "groupId": "4e714e75-5d93-4cc1-8677-d5e3c5b52de9",
                "id": "3d37615b-b8c9-414b-905a-50950ed9c1cc",
                "name": "Method Man"
            },
            {
                "groupId": "4e714e75-5d93-4cc1-8677-d5e3c5b52de9",
                "id": "7be954f8-0c17-4a52-b5e3-6be814f0c538",
                "name": "Biggie Smalls"
            }
        ]
    },
    {
        "id": "9c4b05c5-aca6-4e8a-b338-acf8c304b427",
        "name": "West Coast",
        "rappers": [
            {
                "groupId": "9c4b05c5-aca6-4e8a-b338-acf8c304b427",
                "id": "87eaec09-aced-4315-a284-8be9b9a99645",
                "name": "Tupac"
            }
        ]
    }
]
```