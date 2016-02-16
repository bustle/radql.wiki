## Writing our first API

In RadQL, an API is just a special root GraphQL type. Let's start by creating a `Counter` API, that stores an counter which can be fetched and incremented.

All RadQL services and data types start with a `.yaml` file containing type annotations (an API is both a service and a data type).
This allows the GraphQL implementation to construct its type representations, and provides some documentation of your code.
They're a lot like what `.h` files should be.

### `apis/counter.yaml`
```yaml
--- # META

name: Counter
description: >
  A simple, arbitrary counter.

--- # FIELDS

value:
  type: integer!
  description: >
    The current value of our counter

mod:
  type: number
  args:
    offset: integer
  description: >
    The time of the specified modification, if it exists.
    If no modification is specified,
    it will return the time of the most recent mofication.

--- # MUTATIONS

incrementCounter:
  type: integer!
  args:
    amount: integer!
  description: >
    Increments the counter by the mandatory, specified amount.
    Returns the post-increment counter value.
```

Notice that we gave each field a `description` field. This is strictly optional, but it makes for nicer introspection queries and error messages.
We will be omitting descriptions for brevity.

Also note that we have given `mod` type `number`. This is because `GraphQL` integers are in base32, while our timestamp is in microsecond time.
We use the `number` type to lax the integer limit.

With our API header specified, we must now write its implementation:

### `apis/counter.js`

```js
// API State

let counter = 0
const mods = []

// Field implementations

export function value() {
  return counter
}

export function mod(_ctx, args) {
  const offset = args.offset || 0
  return mods[mods.length - offset - 1]
}

// Mutation implementations

export function incrementCounter(args) {
  mods.push(+Date.now())
  return counter += args.amount
}
```

Note that all functions are of the form `name(ctx, args)` for fields, and `name(args)` for mutations.

Finally we must bind our API to our registry so that it can be served.

### `index.js`

```js
...
import { RadQL
       // Service constructors
       , RadAPI
       } from '../src'

const CounterAPI = RadAPI('apis/counter.yaml', require('./apis/counter'))
const rql = RadQL([CounterAPI])
...
```

Recall that our original `HelloWorldAPI` as a POJO.
The `RadAPI` method is a convenience method that takes a `.yaml` file and an implementation object,
and zips them together. This gives us an additional benefit of being able to import methods
directly from our implementation files, which we will take advantage of later.

We should now be able to perform the following operations through [GraphiQL](http://localhost:3000/graphql)

```graphql
{
  Counter {
    value
    mod
  }
}
# => value: 0, mod: null
```
```graphql
mutation {
  incrementCounter
}
# => error: "amount" argument missing
```
```graphql
mutation {
  incrementCounter(amount: 10)
}
# => 10
```
Note that our mutations are not namespaced to the API. This is because GraphQL only executes serially on the top level of a mutation.
As such, it is imperative to avoid namespace collisions with our mutations.
```graphql
{
  Counter {
    value
    mod
  }
}
# => value: 0, mod: 1455576036771
```
```graphql
mutation {
 incrementCounter(amount: 15)
}
# => value: 25
```
```graphql
{
  Counter {
    mod(offset: 1)
  }
}
# => mod: 1455576036771
```