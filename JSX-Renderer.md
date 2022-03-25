Bulba's most basic configuration is a string-based HTML renderer as shown in many of the examples, however you can optionally use [Snabbdom JSX](https://github.com/snabbdom/snabbdom) (plus some syntax sugar provided by Bulba) instead.

First, make sure you have the [necessary environment](https://github.com/geotrev/bulba#write-with-jsx) to use JSX.

When you're good to go, you can make a new Bulba element exactly as you would with strings, but now with dynamic JSX!

Read about Snabbdom's [JSX syntax](https://github.com/snabbdom/snabbdom#modules-documentation) as it differs from React in several ways. That said, Bulba provides the following syntactic shortcuts:

## Classes

```jsx
// Vanilla Snabbdom
<div class={{ container: true }} />
// Bulba
<div className="container" />
```

## Lifecycle Hooks

```jsx
// Vanilla Snabbdom
<div hook={{ destroy: () => {} }} />
// Bulba
<div hook-destroy={() => {}} />
```

## Dataset

```jsx
// Vanilla Snabbdom
<div dataset={{ fooBar: "baz" }} />
// Bulba
<div data-foo-bar="baz" />
```

## Event Handlers

```jsx
// Vanilla Snabbdom
<div on={{ mouseenter: () => {} }} />
// Bulba
<div on-mouseenter={() => {}} />
```

## Aria attributes

```jsx
// Vanilla Snabbdom
<button attrs={{ "aria-labelledby": "foobar" }}>Click me</button>
// Bulba
<button aria-labelledby="foobar">Click me</button>
```
