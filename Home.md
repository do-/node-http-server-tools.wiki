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

  const {searchParams} = ctx // from the location string
  
  await ctx.readBody ()
  const {bodyParams} = ctx   // see the `parse` option

  try {
    const result = await evaluteMyBusinessMethod ({...searchParams, ...bodyParams})
    await ctx.write (result)
  }
  catch (err) {
    await ctx.writeError (err)
  }

}

http.createServer ({...})
  .on ('request', (_, response) => 
    handle (response)
    .then (..., ...)
  )
  .listen ({...})
```