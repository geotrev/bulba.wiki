As mentioned in the [Use properties & state](https://github.com/geotrev/upgraded-element/wiki/Use-properties-&-state) article, you can still use vanilla properties in the constructor/class. The only difference is such properties _will not_ affect render state in any way.

So what does that mean? Let's look at this example:

```js
class MyCoolElement extends UpgradedElement {
  constructor() {
    super()
    this._isOpen = false
  }

  // Accessors:

  set isOpen(value) {
    if (value === this.isOpen) return
    this._isOpen = value
  }

  get isOpen() {
    return this._isOpen
  }

  // ...
}
```

Here, we have the `_isOpen` property, which is paired with `get`/`set` accessors. In this scenario, _you_ control the outcome of your property. It's effectively invisible to UpgradedElement and all its features.

If you were to then add `isOpen` to the `properties` getter, what do you think happens?

```js
class MyCoolElement extends UpgradedElement {
  static get properties() {
    return {
      isOpen: {
        type: "boolean",
        default: false,
      },
    }
  }

  constructor() {
    super()
    this._isOpen = false
  }

  set isOpen(value) {
    if (value === this.isOpen) return
    this._isOpen = value
  }

  get isOpen() {
    return this._isOpen
  }
}
```

Well, nothing happens, actually! The `properties` definition is completely ignored. In this case, you've "opted out" of the upgrade feature the moment you wrote either a setter or a getter.

Luckily, you can still use those upgrade features directly.

---

UpgradedElement comes with a [handful of methods](https://github.com/geotrev/upgraded-element/wiki/Internal-methods) to manually control things like rendering. You can even manually call lifecycle hooks, too.

To start, let's try to mimic the behavior of UpgradedElement's render lifecycle while using a custom property with accessors. We'll borrow the previous `isOpen` example as a base:

```js
const Types = {
  isOpen: 'boolean'
}

class MyCoolElement extends UpgradedElement {
  // ...

  set isOpen(value) {
    if (value === this.isOpen) return

    // Validate the type is correct
    this.validateType("isOpen", value, Types.isOpen)

    // Store the old value before we set the new one
    const oldValue = this.isOpen
    this._isOpen = value

    // Optionally reflect the property
    this.setAttribute("is-open", String(value))

    // If the attribute changed, trigger the lifecycle
    this.elementAttributeChanged('is-open', oldValue, value)

    // Trigger the lifecycle callback
    this.elementPropertyChanged("isOpen", oldValue, value)

    // Update your view with the new state
    // This automatically triggers `elementDidUpdate`
    // This is async!
    this.requestRender()
  }

  // ...
}
```

**NOTE:** `requestRender` is asynchronous. See [Use lifecycle methods](https://github.com/geotrev/upgraded-element/wiki/Use-lifecycle-methods) to learn how you can track render-state.

This is very verbose and probably not how you want to write a custom property yourself. But here, that's the point: it's an escape hatch that you can use if the current tooling doesn't quite fit your use-case. 

You should use this strategy **sparingly**, especially if you have a mixture of upgraded properties _and_ custom properties.