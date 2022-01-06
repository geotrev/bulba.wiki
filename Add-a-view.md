Writing a view in Rotom can be done with either HTML strings or Snabbdom JSX.

## String View

This is the default configuration and easiest way to use Rotom. It enables you to write HTML in your components as string templates.

First, install `omdomdom` as an additional dependency:

```sh
npm i omdomdom
```

Then write your component:

```js
import { RotomElement, register } from "rotom"

class FirstComponent extends RotomElement {
  render() {
    return `<p>What a cool component</p>`
  }
}

register("first-component", FirstComponent)
```

Both template literals (untagged) and regular strings are valid.

### Snabbdom JSX View

Using Rotom with JSX requires additional configuration.

In this mode, JSX is written with [`snabbdom`](https://github.com/snabbdom/snabbdom), so the below instructions follow [their recommendations](https://github.com/snabbdom/snabbdom#jsx) on setup.

First, install a few additional dependencies:

```sh
$ npm i snabbdom @babel/plugin-transform-react-jsx
```

When importing `rotom`, specify `'rotom/jsx'` as the import path, and import the jsx pragma from `snabbdom`:

```js
import { RotomElement, register } from "rotom/jsx"
import { jsx } from "snabbdom"

class FirstComponent extends RotomElement {
  render() {
    return (
      <p
        attrs={{ id: "foo" }}
        className="bar"
        on={{ mouseenter: (e) => console.log(e.target.innerText) }}
      >
        What a cool component
      </p>
    )
  }
}

register("first-component", FirstComponent)
```

Next, you're going to need some way of transforming the JSX at build time. The easiest way is transpiling your code with Babel using `@babel/plugin-transform-react-jsx` with Snabbdom pragma.

Set up a `babel.config.json` or add to your existing config:

```json
{
  "plugins": [["@babel/plugin-transform-react-jsx", { "pragma": "jsx" }]]
}
```

Learn more about Snabbdom's JSX API in the [modules section](https://github.com/snabbdom/snabbdom#modules-documentation) of their documentation.