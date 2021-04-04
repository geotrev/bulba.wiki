To render a view, you only need to provide a string (or template string) and return it using the `render()` method.

Here's a simple example:

```js
class MyCoolElement extends UpgradedElement {
  // ...

  render() {
    return `Greetings from the USA! My name is George.`
  }
}
```

Since UpgradedElement is state-driven, the string can be decorated using things like properties and other external data. That way if those values change, the component will re-render with the new value automatically.

Here's an example of that:

```js
class MyCoolElement extends UpgradedElement {
  static get properties() {
    return {
      country: {
        default: 'the USA',
        type: 'string'
      }
    }
  }

  render() {
    return `Greetings from ${this.country}! My name is George.`
  }
}
```

[Learn more about using properties.](https://github.com/geotrev/upgraded-element/wiki/Use-properties-&-state)