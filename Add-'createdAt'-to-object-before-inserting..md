```js
// init
const r = require('rethinkdb');
const Traits = require('rethinkdb-traits');

const Base = Traits.config({
    db: 'test',
    user: 'test',
    password: ''
});

const modelCreate = Traits.modelCreateFrom(Base);

modelCreate('people', {
     create: function (rql, object, options) {
         return rql.insert({}, object, Object.assign({ createdAt: r.now()}), options);
     },
     after: {
         function (rql) {
             return rql('changes')(0)('new_val');
         } 
     }
}).then( (_Person) => {
    Person = _Person;
});
```
Somewhere in your (hapi?)app
```js
handler: (req,reply) => {
    Person.create({
        name: 'John Doe'
    }).then( (person) => {

        reply(person);
    }).catch( (err) => {

        reply(err.message).code(500);
    });
}
```