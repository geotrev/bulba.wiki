To add event listeners, it's like you would do in any ES6 class. First, bind the handler in your element's `constructor`, then call it.

```js
constructor() {
  this.handleClick = this.handleClick.bind(this)
}
```

Then you can register events using `addEventListener` (in `elementDidMount`, for example). Make sure you deregister the event listener (in `elementWillUnmount`, for example`).

```js
handleClick() {
  // bound handler
}

elementDidMount() {
  this.button = this.shadowRoot.querySelector(".my-button")
  this.button.addEventListener("click", this.handleClick)
}

elementWillUnmount() {
  this.button.removeEventListener("click", this.handleClick)
}
```

There are virtually no restraints as far as how you would like to utilize DOM events. 