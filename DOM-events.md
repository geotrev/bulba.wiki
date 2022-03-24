Event listeners are vanilla javascript in Bulba. Bind the handler and create an event listener normally.

First, bind the handler (either in the constructor or in `onMount`).

```js
constructor() {
  this.handleClick = this.handleClick.bind(this)
}
```

Then you can register events by querying the element and adding a new listener. **Always wait to query** until `onMount`, as no nodes will have rendered until then.

```js
handleClick() {
  // ...
}

// always wait to query until onMount
onMount() {
  this.button = this.shadowRoot.querySelector(".my-button")
  this.button.addEventListener("click", this.handleClick)
}

onUnmount() {
  this.button.removeEventListener("click", this.handleClick)
}
```

Note that if you add any events, make sure you deregister it in `onUnmount`.

---

If you're using JSX, then event handlers can be bound directly in JSX via the `on` property. See [Snabbdom's documentation](https://github.com/snabbdom/snabbdom#the-eventlisteners-module) for more.
