# 01. Vue Components and Props

## What we are learning

In Vue, a **component** is a reusable piece of the user interface. A page can be divided into smaller components so that each part has its own responsibility.

A component can receive information from the component that uses it. This incoming information is called **props** (short for properties).

## Our project example

We studied this code from the Bank Advice Report page:

```vue
<BaseBreadcrumb title="Bank Advice Report" :breadcrumbs="items"></BaseBreadcrumb>
```

Let's understand it piece by piece.

### 1. `<BaseBreadcrumb>`

- The opening tag tells Vue to render a component named `BaseBreadcrumb`.
- The component is likely defined in another file in the project and is being reused here.
- The closing tag `</BaseBreadcrumb>` marks the end of this component's content.
- This component is responsible for displaying the breadcrumb area of the page.

### 2. `title="Bank Advice Report"`

This passes a **static string** to the component through a prop named `title`.

- `title` is the prop name.
- `=` assigns a value to the prop.
- `"Bank Advice Report"` is the literal text being passed.

The value is written directly in the template, so it does not need JavaScript binding.

### 3. `:breadcrumbs="items"`

The colon `:` is Vue's shorthand for `v-bind:`.

So this:

```vue
:breadcrumbs="items"
```

is the same as:

```vue
v-bind:breadcrumbs="items"
```

It tells Vue to evaluate `items` as a JavaScript expression and pass its value to the child component.

- `breadcrumbs` is the prop name that the child receives.
- `items` is the variable in the parent component.
- The colon is important: without it, Vue would pass the literal text `"items"`, not the variable's value.

For example, the parent component might define:

```javascript
const items = [
  { title: 'Home', disabled: false, href: '/' },
  { title: 'Payroll', disabled: false, href: '/payroll' },
  { title: 'Bank Advice Report', disabled: true, href: '' }
]
```

Here, `items` is an array containing breadcrumb objects. Each object describes one breadcrumb item.

This is an illustrative example of the kind of data that could be passed. The exact structure expected by the project depends on how `BaseBreadcrumb` is implemented.

## Static value vs dynamic binding

| Template code | What is passed |
|---|---|
| `title="pageTitle"` | The literal text `pageTitle` |
| `:title="pageTitle"` | The value stored in the JavaScript variable `pageTitle` |

Use a normal attribute when you want to pass a fixed string. Use `:` / `v-bind:` when you want to pass a JavaScript value, such as a variable, array, object, number, or expression.

## How parent and child work together

1. The parent page has data, such as the `items` array.
2. The parent uses `<BaseBreadcrumb>` in its template.
3. The parent passes `title` and `breadcrumbs` as props.
4. The child component receives those props and uses them to display the breadcrumb UI.

This is a common Vue pattern: **the parent passes data down to the child through props**.

## Key takeaways

- Components help divide a page into reusable UI pieces.
- Props allow a parent component to pass data to a child component.
- `title="..."` passes a literal string.
- `:propName="expression"` binds a JavaScript expression to a prop.
- `:` is shorthand for `v-bind:`.

## Practice questions

1. What is the difference between `title="pageTitle"` and `:title="pageTitle"`?
2. In `:breadcrumbs="items"`, which part is the prop name and which part is the parent variable?
3. Why might a page use a reusable `BaseBreadcrumb` component instead of writing the breadcrumb markup on every page?

---
*Notes are based on the Vue code studied from the EduplusCampus project. Examples are simplified for learning.*
