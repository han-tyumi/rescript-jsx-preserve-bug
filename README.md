# ReScript JSX Preserve Mode Bug

Minimal reproduction of a bug where JSX preserve mode generates invalid JSX for external component bindings.

## Steps to Reproduce

```bash
npm install
npx rescript build
cat Test.jsx
```

## Expected Output

```jsx
let test = <SomeLib.Head>
  <div />
</SomeLib.Head>;
```

## Actual Output

```jsx
let test = <prim => SomeLib.Head(prim)>
  {Primitive_option.some(<div />)}
</prim => SomeLib.Head(prim)>;
```

The `<prim => ...>` syntax is not valid JSX.

## Notes

- Lowercase DOM elements work correctly (`<div>` stays as `<div>`)
- Internal component modules work correctly (`<MyComponent.make>`)
- External component bindings produce invalid arrow function syntax
