Declarations API allows you to paint declarations from your package based on scopes

#### Defining a provider

You'll need to add this in your `package.json`

```js
"providedServices": {
  "declarations": {
    "versions": {
      "1.0.0": "provideDeclarations"
    }
  }
}
```

and you should return a provider object from `provideDeclarations` function of your package

__Note:__ You can return more than one providers at once by wrapping them in an array

```js
module.exports = {
  activate: function() {
    console.log('activate')
  },
  provideDeclarations: function() {
    // Structure of an provider object
    return {
      grammarScopes: ['source.js'],    // ['*'] also works
      getDeclarations: function({textEditor, visibleRange}) {
        // Note: You can also return a Promise
        return [
          {
            range: [[0, 0], [0, 4]],
            source: {
              filePath: '/tmp/test.txt',
              position: [5, 0]
            }
          },
          {
            range: [[0, 0], [0, 4]],
            source: {
              filePath: '/tmp/test.txt'
            }
          }
        ]
      }
    }
  }
}
```