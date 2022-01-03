If you're here to learn about Rotom, you're in the right place!

At its core, Rotom simply creates [custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements), which can then be used in virtually any context so long as HTML (or some other abstraction of it, such as JSX) is available.

Creating a new element is cheap and easy. You can do so by extending the base constructor, `RotomElement`. No exports required!

Once you've [installed](https://github.com/geotrev/rotom/tree/master#install) the package, you can quickly spin up a custom element for yourself:

```js
import { RotomElement, register } from "rotom"

class FancyHeading extends RotomElement {
  static get styles() {
    return `
      :host {
        display: inline-block;
      }

      .is-fancy {
        font-family: Baskerville; 
        color: fuchsia; 
      }
    `
  }

  render() {
    return `
      <h2 class='is-fancy'>
        <slot></slot>
      </h2>
    `
  }
}

register("fancy-heading", FancyHeading)
```

What's going on here?

- You've defined an rotom element instance with a view and css.
- You’ve registered the element to the page.

Import or link to your element file in your project or page and use it:

```html
<script src="/path/to/fancy-header.js" type="module"></script>
<div>
  <fancy-header>Am I fancy enough yet?</fancy-header>
  <p>I was fancy before everyone else.</p>
</div>
```

That's it! Remember: at the end of the day, RotomElement is a _thin_ wrapper around `HTMLElement` that enhances your custom element capabilities.

---

Rotom also exports a helper function called [`validateType`](https://github.com/geotrev/rotom/wiki/Methods-&-Utilities#validatetypethisarg-propertyname-value-expectedtype-named-export) to type-check your properties when using custom accessors in your component class.

---

Check out the sidebar to the right to learn about using even more about the tools at your disposal with this base class. 👉
