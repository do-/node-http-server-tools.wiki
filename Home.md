```js
const {HttpRequestContext} = require ('http-server-tools')

async function handle (response) {

  const ctx = new HttpRequestContext (response, {

//    keepBody    : () => false,             // always fetch the request body
//    parse       : s => JSON.parse (s),     // for .bodyParams

//    stringify   : o => JSON.stringify (o), // for .write ({...})
//    createError : e => createError (500, e, {expose: false}),

//    charset     : 'utf-8'
//    contentType : ...

  })

  const p = ctx.searchParams // from the location string

}

http.createServer ({...})
  .on ('request', (_, response) => 
    handle (response)
    .then (..., ...)
  )
  .listen ({...})
```