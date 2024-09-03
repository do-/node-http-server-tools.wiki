`HttpStaticSite` is a tiny web server publishing the content of a given `root` directory.

It is merely a demonstration code for [`HttpRequestContext`](https://github.com/do-/node-http-server-tools/wiki), by no means intended for use in a production environment.

# Usage

```js
const {HttpStaticSite} = require ('http-server-tools')

const mySite = new HttpStaticSite ({
   root : '/~/my-site/document-root',
// index: 'index.html',
})

http.createServer ({/**/})
  .on ('request', (_, response) => mySite.handle (response).then (
    ()  => (), 
    err => console.log (err)
  ))
  .listen ({host: '127.0.0.1', port: 8000})
```

# Methods

## [`handle (response)`](https://github.com/do-/node-http-server-tools/blob/9221a9f969727dca24c5382a1be9e7b4f2f5ee8f/lib/HttpStaticSite.js#L75)