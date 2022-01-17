Rotom's most basic configuration is a string-based HTML renderer as shown in many of the examples, however you can optionally use [Snabbdom JSX](https://github.com/snabbdom/snabbdom) (plus some syntax sugar provided by Rotom) instead.

First, make sure you have the [necessary environment](https://github.com/geotrev/rotom#write-with-jsx) to use JSX.

When you're good to go, you can make a new Rotom element exactly as you would with strings, but now with dynamic JSX!

Read about Snabbdom's [JSX syntax](https://github.com/snabbdom/snabbdom#modules-documentation) as it differs from React in several ways. That said, Rotom provides the following syntactic shortcuts:

## Classes

```jsx
// Vanilla Snabbdom
<div class={{ container: true }} /> 
// Rotom
<div className="container" />
```

## Lifecycle hooks

```jsx
// Vanilla Snabbdom
<div hook={{ destroy: () => {} }} /> 
// Rotom
<div hook-destroy={() => {}} />
```

## Dataset

```jsx
// Vanilla Snabbdom
<div dataset={{ fooBar: "baz" }} /> 
// Rotom
<div data-foo-bar="baz" />
```

## Event Handlers

```jsx
// Vanilla Snabbdom
<div on={{ mouseenter: () => {} }} /> 
// Rotom
<div on-mouseenter={() => {}} />
```

## Aria attributes

```jsx
// Vanilla Snabbdom
<button attrs={{"aria-labelledby": "foobar" }}>Click me</button> 
// Rotom
<button aria-labelledby="foobar">Click me</button> 
```