Superagent has two versions: browser-only and Node-only.

By default webpack will try to compile the browser-only version. If you're bundling for non-browser environment, you need to [set webpack's `target` accordingly](https://webpack.js.org/concepts/targets/).
