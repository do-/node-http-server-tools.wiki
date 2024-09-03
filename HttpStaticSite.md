```js
const {HttpStaticSite} = require ('http-server-tools')

const mySite = new HttpStaticSite ({
   root : '/~/my-site/document-root',
// index: 'index.html',
})

http.createServer ({...})
  .on ('request', (_, response) => 
    mySite.handle (response)
      .then (..., ...)
  )
  .listen ({...})
```