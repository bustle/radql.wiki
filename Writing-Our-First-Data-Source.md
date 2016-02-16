
To persist our data, we need to write a data source, lets persist our records to redis. To begin, we need to install `ioredis` and `bluebird`:

```bash
npm install --save ioredis bluebird
```

For each type, `TypeName`, we will have an index `TypeName:index` storing a sorted set of all object names

The simplest way of implementing a data source is to write a service factory:

### `sources/redis/Service.js`

```js
import Redis   from 'ioredis'
import Promise from 'bluebird'

function response([err, res]) {
  if (err)
    throw new Error(err)
  return res
}

export default function Service (typeName) {

  const redis = new Redis
    ( { db: 4
      , keyPrefix: `rql:${typeName}:`
      } )

  const operations =
    { redis
    , all: () =>
        redis.zrange(`index`, 0, -1)
          .then(operations.getMany)
    , get: name =>
        redis.hgetall(`${name}:attrs`)
    , getMany: names => {
        const p = redis.pipeline()
        for (let i = 0; i < names.length; i++)
          p.hgetall(`${names[i]}:attrs`)
        return p.exec()
          .map(response)
      }
    , create: attrs => {
        const t = redis.multi()
        t.zadd(`index`, +Date.now(), attrs.name)
        t.hmset(`${attrs.name}:attrs`, attrs)
        return t.exec()
          .map(response)
          .return(attrs)
      }
    , update: (attrs) =>
        redis.hmset(`${attrs.name}:attrs`, attrs)
          .return(attrs)
    }

  return operations

}

// CREATE FIXTURES

const Person = Service('Person')

Person.create
  ( { name: 'daria'
    , counters: JSON.stringify(["a", "b"])
    } )

Person.create
  ( { name: 'jane'
    , counters: JSON.stringify([])
    } )
```

Notice that our new service will return promises instead of immediate results:

### `models/person/service.js`
```js
import Service from '../../sources/redis/Service'
import Promise from 'bluebird'

const Person = Service('Person')

function serialize(attrs) {
  return attrs &&
    { name: attrs.name
    , counters: JSON.stringify(attrs.counters || [])
    }
}

function deserialize(attrs) {
  return attrs &&
    { name: attrs.name
    , counters: JSON.parse(attrs.counters || "[]")
    }
}

// Fields

export function get(_ctx, args) {
  return Person.get(args.name)
    .then(deserialize)
}

export function all(_ctx, args) {
  return Person.all()
    .map(deserialize)
}

// Mutations

export function create(args) {
  return Person.create(serialize(args))
    .then(deserialize)
}

export function addCounter(args) {
  return Person.get(args.name)
    .then(deserialize)
    .then(person => {
      person.counters.push(args.counterName)
      return Person.update(serialize(person))
        .return(person)
    })
}
```

The Counter can be implemented in a similar way.