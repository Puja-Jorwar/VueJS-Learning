# 03. Understanding a Year Dropdown Field

## What we are learning

In this lesson, we study a Year dropdown from the Bank Advice Report page. The field uses a project component named `SelectField` inside a Vuetify grid column.

We focus on the template code only. The related script was shared as reference material, but its variables and methods will be studied separately in later steps.

## Our project example

```vue
<v-col cols="12" sm="4">
    <SelectField
        :items="calenderYearList"
        item-title="name"
        item-value="id"
        density="comfortable"
        variant="outlined"
        color="primary"
        v-model="year"
        required="true"
        label="Year"
        :rules="[(v) => v === 0 || !!v || 'Required']"
        :error-messages="error.year ? 'Please Select Year' : ''"
        @update:modelValue="onYearChangeGetMonth();onYearChangesGetSchool();"
    />
</v-col>
```

## 1. The Vuetify grid column: `v-col`

```vue
<v-col cols="12" sm="4">
```

`v-col` is a Vuetify grid component. Vuetify's grid is based on 12 columns.

- `cols="12"`: on extra-small screens, the column takes all 12 grid columns (full width).
- `sm="4"`: at the small breakpoint and above, the column takes 4 of 12 columns (one-third of the row width).

This controls the layout and responsiveness of the dropdown's surrounding column.

## 2. The `SelectField` component

```vue
<SelectField ... />
```

`SelectField` is the component used for the dropdown. In this project it is imported from `@/components/shared/SelectField.vue`, so it is a project component rather than a built-in HTML tag.

The self-closing syntax `/>` is used because no child content is placed between opening and closing tags.

### Dropdown options

```vue
:items="calenderYearList"
item-title="name"
item-value="id"
```

- `:items="calenderYearList"`: passes the JavaScript value held in `calenderYearList` to the component. The colon is shorthand for `v-bind:`.
- `item-title="name"`: tells the select which property of each option object to display as its title.
- `item-value="id"`: tells the select which property of each option object to use as the option's value.

For example, the options might have this shape:

```javascript
[
  { id: 2025, name: "2025" },
  { id: 2026, name: "2026" }
]
```

With this example, the user sees the year name, while the selected value comes from the `id` property. This is an illustrative example; the actual options are prepared by the page's script.

### Appearance and label

```vue
density="comfortable"
variant="outlined"
color="primary"
label="Year"
```

These props configure the field's appearance:

- `density="comfortable"`: uses the comfortable density setting.
- `variant="outlined"`: requests an outlined field style.
- `color="primary"`: uses the application's primary theme color.
- `label="Year"`: sets the field label to “Year”.

These are component props, not Vue directives.

## 3. Two-way binding with `v-model`

```vue
v-model="year"
```

This connects the selected dropdown value with the component's `year` data property.

In a Vue 3 component, a custom component commonly supports `v-model` through a `modelValue` prop and an `update:modelValue` event:

- The parent passes the current value to the child.
- When the selection changes, the child emits `update:modelValue` with the new value.
- Vue updates the parent's `year` property.

The exact implementation is in the project's `SelectField.vue` component; this lesson explains how the template uses the model.

## 4. The required prop

```vue
required="true"
```

This passes a prop named `required` with the text value `"true"` in the template syntax shown. How the custom `SelectField` interprets it depends on how that component declares and uses the prop.

For a Boolean prop, Vue templates commonly use `required` or `:required="true"`. We should inspect the component before deciding whether changing this particular usage is appropriate.

## 5. Validation rules: `:rules`

```vue
:rules="[(v) => v === 0 || !!v || 'Required']"
```

The colon means this prop receives a JavaScript expression, not a plain text string.

The expression is an array containing one arrow function:

```javascript
[(v) => v === 0 || !!v || 'Required']
```

Breakdown:

- `[ ]`: creates an array. The validation rule is placed inside this array.
- `(v)`: declares the function parameter. The validation system supplies the current field value as `v`.
- `=>`: arrow-function syntax.
- `v === 0`: checks whether the value is exactly the number zero.
- `||`: logical OR. JavaScript evaluates the next part when the previous part is falsy.
- `!!v`: converts the value to a Boolean. For example, `!!2026` is `true`, while `!!0` is `false`.
- `'Required'`: the message returned if neither earlier condition passes.

The rule therefore accepts zero or another truthy value. If the value is neither, it returns the message `'Required'`.

Why explicitly check `v === 0`? Because JavaScript treats numeric zero as falsy. Without that first check, `!!0` would be false.

## 6. Conditional error message: `:error-messages`

```vue
:error-messages="error.year ? 'Please Select Year' : ''"
```

This uses the JavaScript ternary operator.

General pattern:

```javascript
condition ? valueWhenTrue : valueWhenFalse
```

In our example:

- `error.year` is the condition. The dot accesses the `year` property of the `error` object.
- If `error.year` is truthy, the expression returns `'Please Select Year'`.
- Otherwise, it returns an empty string `''`.

The colon at the beginning of `:error-messages` binds the result of this expression to the component prop.

## 7. Listening for the model update event

```vue
@update:modelValue="onYearChangeGetMonth();onYearChangesGetSchool();"
```

- `@` is shorthand for `v-on:`, Vue's event-listening directive.
- `update:modelValue` is the event name.
- The two function calls are the event handler expression.

When the component emits this event, the handler calls:

1. `onYearChangeGetMonth()`
2. `onYearChangesGetSchool()`

The semicolon `;` separates the two JavaScript statements. They are called in the written order. These function names suggest their purpose, but their exact behavior depends on their method definitions, which we will study separately.

In Vue 3, this event is commonly used by custom components to support `v-model`. The event handler here adds two more actions when the model value is updated.

## 8. Putting the field together

At a high level, this template:

1. Places the dropdown in a responsive Vuetify grid column.
2. Supplies the available options and tells the select which properties to display and use as values.
3. Connects the selected value to `year` with `v-model`.
4. Supplies a validation rule and a conditional error message.
5. Listens for `update:modelValue` and calls two methods when that event is emitted.

## Key takeaways

- `v-col` controls responsive layout in Vuetify's grid.
- `SelectField` is a reusable project component.
- `:items` binds a JavaScript value to a prop.
- `item-title` and `item-value` configure which option properties are displayed and selected.
- `v-model` connects a component's value to parent state.
- `:rules` passes an array of validation functions.
- `!!value` converts a value to a Boolean.
- The ternary operator chooses between two values based on a condition.
- `@` listens for a component event.
- `update:modelValue` is commonly used by Vue 3 custom components to update a `v-model` value.

## Practice questions

1. In `:items="calenderYearList"`, what does the colon do?
2. What is the difference between `item-title="name"` and `item-value="id"`?
3. Why does the validation rule check `v === 0` before checking `!!v`?
4. What does the ternary expression return when `error.year` is false?
5. Which two methods are called when `update:modelValue` is emitted?

---
*Notes are based on the Year dropdown template studied from the EduplusCampus project. The related script was shared as reference and is intentionally not explained in this lesson.*
