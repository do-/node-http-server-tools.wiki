```js
const {HttpRequestContext} = require ('http-server-tools')

http.createServer ({...}).on ('request', (_, response) => {

  const ctx = new HttpRequestContext (response, {

//    keepBody    : () => false,             // always fetch the request body
//    parse       : s => JSON.parse (s),     // for .bodyParams

//    stringify   : o => JSON.stringify (o), // for .write ({...})
//    createError : e => createError (500, e, {expose: false}),

//    charset     : 'utf-8'
//    contentType : ...

  })

  

}).listen ({...})

```