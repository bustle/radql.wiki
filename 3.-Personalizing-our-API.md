In many applications, our API must perform some root operation, such as authentication.
This is the key difference between an API and a regular service, which we will explore further below.

Let's create a personalized counter:

### `apis/mycounter.yaml`

```yaml
--- # META

name: MyCounter
resolve:
  name: getCounter
  args:
    name: string!

--- # FIELDS

name: string

value: integer!

mods: [ number ]

mod:
  type: number
  args:
    offset: integer

--- # MUTATIONS

createMyCounter:
  type: MyCounter
  args:
    name: string!
    value: integer

incrementMyCounter:
  type: integer!
  args:
    name: string!
    amount: integer!
```

Notice that we added a `resolve` field to our `meta` document.

Also notice that the `name`, `value`, and `mod` fields are just type representations and nothing more.
This is a shorthand for simple fields.
That is to say, `value` has a resolve function of `ctx => ctx.value`.

The convenience of such a shorthand will be more apparent when we look at the implementation:

### `apis/mycounter.js`
```js
// API State

const counters =
  { a: { name: 'a'
       , value: 0
       , mods: []
       }
  , b: { name: 'b'
       , value: 10
       , mods: []
       }
  }

// Resolve function

export function getCounter(args) {
  return counters[args.name]
}

// Field implementations

export function mod(ctx, args) {
  const offset = args.offset || 0
  return ctx.mods[ctx.mods.length - offset - 1]
}

// Mutation implementations

export function createMyCounter(args) {
  const counter =
    { name: args.name
    , value: args.value || 0
    , mods: []
    }
  return counters[args.name] = counter
}

export function incrementMyCounter(args) {
  const counter = counters[args.name]
  if (!counter)
    throw new Error("Counter not found")
  counter.mods.push(+Date.now())
  return counter.value += args.amount
}
```

Notice that we supplied no implementation for the fields `name`, `value`, or `mods` fields,
and that our new `mod` field must use the current context to provide a value.

Meanwhile, because our mutations are top-level, they cannot infer context.

### `index.js`
```js
...
const APIs =
  [ RadAPI('apis/counter.yaml', require('./apis/counter'))
  , RadAPI('apis/mycounter.yaml', require('./apis/mycounter'))
  ]
const rql = RadQL(APIs)
...
```

We can now perform the following queries:

```graphql
{
  a: MyCounter(name: "a") {
    name
    value
    mods
  }
  b: MyCounter(name: "b") {
    name
    value
    mods
  }
  c: MyCounter(name: "c") {
    name
    value
    mods
  }
}
# => a: { name: "a", value: 0, mods: [] }
# => b: { name: "b", value: 10, mods: [] }
# => c: null
```

And notice that our mutations do not affect other counters:
```graphql
mutation {
  m1: createMyCounter(name: "c", value: 15) {
    name
    value
  }
  m2: incrementMyCounter(name: "a", amount: 10)
  m3: incrementMyCounter(name: "b", amount: 15)
  m4: incrementMyCounter(name: "c", amount: 20)
  m5: incrementMyCounter(name: "c", amount: 30)
}
# => m1: { name: "c", value: 15 }
# => m2: 10
# => m3: 25
# => m4: 35
# => m5: 65
```
```graphql
{
  a: MyCounter(name: "a") {
    value
    mods
  }
  b: MyCounter(name: "b") {
    value
    mods
  }
  c: MyCounter(name: "c") {
    mods
    mod(offset: 1)
  }
}
# => a: { value: 10, mods: [ 1455579202841 ] }
# => b: { value: 25, mods: [ 1455579202842 ] }
# => c: { mods: [ 1455579202843, 1455579202844 ], mod: 1455579202843 }
```