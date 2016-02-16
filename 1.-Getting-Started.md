A starter package is provided in the [`/starter/`](https://github.com/bustlelabs/radql/tree/master/starter) directory, to begin:

```bash
git clone https://github.com/bustlelabs/radgraph
mkdir myProject
cp -r radgraph/starter myProject
cd myProject
npm install
npm start
```

This should start an `express-graphql` server with `GraphiQL` enabled at [localhost:3000/graphql](http://localhost:3000/graphql).

A dummy API should exist that allows just one query:

```graphql
{
  HelloWorld {
    hello
  }
}

# => { data:
#      { HelloWorld:
#        { hello: "world"
#        }
#      }
#    }