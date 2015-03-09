Migrating from v0.x to v1.x

* callback for `.end()` will always be passed `err, res`. Arity is no longer used to detect response only.

Before
```js
superagent
.get('/foo')
.end(function(res) {
});
```

After
```js
superagent
.get('/foo')
.end(function(err, res) {
});
```