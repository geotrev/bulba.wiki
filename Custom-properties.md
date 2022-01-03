As mentioned in the [properties & state](https://github.com/geotrev/rotom/wiki/properties-&-state) article, you can still use vanilla properties in the constructor/class. The only difference is such properties _will not_ affect render state in any way.

So what does that mean? Let's look at this example:

```js
import { register, RotomElement } from "rotom"

class MyCoolElement extends RotomElement {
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

Here, we have the `_isOpen` property, which is paired with `get`/`set` accessors. In this scenario, _you_ control the outcome of your property. It's effectively invisible to Rotom and all its features.

If you were to then add `isOpen` to the `properties` getter, what do you think happens?

```js
import { register, RotomElement } from "rotom"

class MyCoolElement extends RotomElement {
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

Well, nothing happens, actually! The `properties` definition is completely ignored. In this case, you've "opted out" of a property upgrade the moment you wrote either a setter or getter.

Luckily, you can still use the features powering upgraded properties directly.

---

Rotom comes with a [handful of methods](https://github.com/geotrev/rotom/wiki/Methods-&-Utilities) to manually control things like rendering. You can even manually call lifecycle hooks, too.

To start, let's try to mimic the behavior of Rotom's render lifecycle while using a custom property with accessors. We'll borrow the previous `isOpen` example as a base:

```js
import { validateType, RotomElement , register } from "rotom"

const Types = {
  isOpen: 'boolean'
}

class MyCoolElement extends RotomElement {
  // ...

  set isOpen(value) {
    if (value === this.isOpen) return

    // Validate the type is correct
    this.validateType(this, "isOpen", value, Types.isOpen)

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

**NOTE:** `requestRender` is asynchronous. See [Use lifecycle methods](https://github.com/geotrev/rotom/wiki/lifecycle-methods) to learn how you can track render state.

This is very verbose and probably not how you want to write a custom property yourself. But here, that's the point: it's an escape hatch that you can use if the current tooling doesn't quite fit your use-case. 

You should use this strategy **sparingly**, especially if you have a mixture of upgraded properties _and_ custom properties.