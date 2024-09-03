`HttpStaticSite` is a tiny web server publishing the static content of a given `root` directory.

It is merely a demo for [`HttpRequestContext`](https://github.com/do-/node-http-server-tools/wiki), by no means intended for use in any production environment.

Only static content is published. Directories are presented by `index` files, no listing is implemented.

[Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) and [Content-Length](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Length) are set based on file name and size respectively, no other HTTP header is added.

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
    err => console.log (err.path ? `File not found: ${err.path}` : err)
  ))
  .listen ({host: '127.0.0.1', port: 8000})
```

# Methods

## [`handle (response)`](https://github.com/do-/node-http-server-tools/blob/9221a9f969727dca24c5382a1be9e7b4f2f5ee8f/lib/HttpStaticSite.js#L75)
This top level asynchronous method is to be called from an [http.Server](https://nodejs.org/docs/latest/api/http.html#class-httpserver) directly or through some router.

For a given [ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse) `response`, it writes therein the HTTP message based on `this.getStream (this.getFilePath (response.req.url))` (see below).

The result, normally, is undefined.

The first error occurred, is both written into the `response` (if possible) and thrown up from the method.

## [`getFilePath (url)`](https://github.com/do-/node-http-server-tools/blob/9221a9f969727dca24c5382a1be9e7b4f2f5ee8f/lib/HttpStaticSite.js#L49C2-L49C19)
For a given [`url`](https://nodejs.org/api/url.html), it returns the corresponding absolute file path under `this.root`.

If the path correnponds to a directory, `index` file is used instead.

If the file doesn't exist, an error is thrown (see below)

### [`assertExists (path)`](https://github.com/do-/node-http-server-tools/blob/9221a9f969727dca24c5382a1be9e7b4f2f5ee8f/lib/HttpStaticSite.js#L29C2-L29C21)
Throws a `404` [http error](https://www.npmjs.com/package/http-errors) with additional `path` field unless the `path` is not found in the file system. Otherwise, does nothing.

## [`getStream (path)`](https://github.com/do-/node-http-server-tools/blob/9221a9f969727dca24c5382a1be9e7b4f2f5ee8f/lib/HttpStaticSite.js#L65C2-L66C1)
For a given absolute file path, it returns the corresponding [stream.Readable](https://nodejs.org/docs/latest/api/stream.html#class-streamreadable) fith the additional `[HttpRequestContext.CONTENT_TYPE]` field set.

### [`getMimeType (path)`](https://github.com/do-/node-http-server-tools/blob/9221a9f969727dca24c5382a1be9e7b4f2f5ee8f/lib/HttpStaticSite.js#L41C2-L41C20)
For a given file `path`, it returns the corresponding [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) using [`mime-db`](https://www.npmjs.com/package/mime-db).