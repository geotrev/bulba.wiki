Because not all technical designs in the wild can service every use-case, here are some methods to manually handle renders, type checking, and the like. They are a mix of class methods and functions exported by the package.

## `requestRender` (instance method)

Manually schedules an asynchronous render.

To track the results of the manual render, you can set an internal property and check its value via `elementDidUpdate` like so:

```js
onUpdate() {
  if (this._renderRequested) {
    // Set tracker to false to prevent unrelated renders
    // from reaching this block by accident
    this._renderRequested = false
    doSomeOtherStuff()
  }
}

someCallbackMethod() {
  this.doSomeStuff()

  // Set tracker just before render is called
  this._renderRequested = true
  this.requestRender()
}
```

Note that `requestRender` triggers an asynchronous render event and won't have resolved immediately.

## `elementId` (instance property)

This is an internal accessor that returns a unique identifier. E.g., `252u296xs51k7p6ph6v`.

You can access the id using the `element-id` attribute on the host.

## `validateType(thisArg, propertyName, value, expectedType)` (named export)

_UPDATED: This was an instance method in versions `0.7.x` and lower.._

Compares your property type. Useful if you are doing computations or other manipulations involving a reflected property.

**Use this method with caution for reflected properties.** You run the risk of XSS vulnerabilities. Be sure to sanitize the value first.

---

In addition to the above, all [lifecycle methods](https://github.com/geotrev/rotom/wiki/lifecycle-methods) are available to be called manually, if necessary.