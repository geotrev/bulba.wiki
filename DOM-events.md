Event listeners in Upgraded Element aren't special. In fact, there is no custom hooks or bindings; it's just raw javascript. 

First, bind the handler in your element's `constructor`.

```js
constructor() {
  this.handleClick = this.handleClick.bind(this)
}
```

Then you can register events by querying the element and adding a new listener:

```js
handleClick() {
  // bound handler
}

elementDidMount() {
  // always wait to query until elementDidMount!
  this.button = this.shadowRoot.querySelector(".my-button")
  this.button.addEventListener("click", this.handleClick)
}

elementWillUnmount() {
  this.button.removeEventListener("click", this.handleClick)
}
```

Note that if you add any events, make sure you deregister it in `elementWillUnmount`.

There are virtually no restraints as far as how to utilize DOM events.