- `parentNode` becomes `target`
- `Binding.identifier` removed 
- `onRendered` rename to `OnConnected`
- Nesting model inside a `ModelDefinition` is now done through the `childModel` property:
```js
{
  "childModel": {
    "model": MyModel
    //...
  }
}
```
- identifiers always returns a Binding instance, to access its root element use `Binding.elements` instead
- `DocumentFragment` API (when `tagName` is omitted) removed
