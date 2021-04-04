If you're here to learn about UpgradedElement, you're in the right place!

At its core, UpgradedElement simply creates [custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements), which can then be used in virtually any context so long as HTML (or some other abstraction of it, such as JSX) is available.

As such, creating a new element is cheap and easy with UpgradedElement. You can do so by extending the base constructor, `UpgradedElement`.

Once you've [installed](https://github.com/geotrev/upgraded-element/tree/master#install) the package, you can quickly spin up a custom element for yourself:

```js
import { UpgradedElement, register } from "upgraded-element"

class FancyHeading extends UpgradedElement {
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

- You've upgraded a custom element using `UpgradedElement`
- You created a `static` getter that returns a simple string with CSS
- You written a simple view template containing a heading and a slot

Import or link to your element file in your project or page and use it:

```html
<script src="/path/to/fancy-header.js" type="module"></script>
<div>
  <fancy-header>Am I fancy enough yet?</fancy-header>
  <p>I was fancy before everyone else.</p>
</div>
```

That's it! Remember: at the end of the day, UpgradedElement is a _thin_ wrapper around `HTMLElement` that enhances your custom element capabilities.

Check out the sidebar to the right to learn about using even more about the tools at your disposal with this base class. 👉