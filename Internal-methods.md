Because not all technical designs in the wild can service every use-case, here are some hooks to access the methods which handle renders, type checking, and the like.

#### `requestRender`

Manually schedules an asynchronous render.

To track the results of the manual render, you can set an internal property and check its value via `elementDidUpdate` like so:

```js
elementDidUpdate() {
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

#### `elementId`

This is an internal accessor that returns a unique identifier. E.g., `252u296xs51k7p6ph6v`.

You can access the id using the `element-id` attribute on the host.

#### `validateType(propertyName, value, type)`

The internal method which compares your property type. Useful if you are doing computations or other manipulations involving a reflected property.

**Use this method with caution for reflected properties.** You run the risk of an XSS attack. Be sure to sanitize the value first.

---

In addition to the above, all [lifecycle methods](https://github.com/geotrev/upgraded-element/wiki/Use-lifecycle-methods) are available to be called manually, if necessary.