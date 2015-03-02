If you have trouble compiling superagent with Webpack (e.g. it says it requires `fs`), you can either use superagent's browser version directly (`require('superagent/lib/client')`), or fix your Webpack settings:

Add:
```js
plugins.push(new webpack.DefinePlugin({ "global.GENTLY": false }));
```

and

```js
node: {
  __dirname: true,
}
```
to webpack's config.