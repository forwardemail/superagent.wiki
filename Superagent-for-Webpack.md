  
For Webpack add:
````
plugins.push(new webpack.DefinePlugin({ "global.GENTLY": false }));
````
and
````
node: {
  __dirname: true
}
```
to webpack's config.