# 04. Conditional Buttons and Click Events

## What we are learning

In this lesson, we study three buttons from the Bank Advice Report page:

- Excel
- Print
- Release Partial Salary

We learn how Vue decides whether to display each button, how click events call methods, and how a loading state is connected to a button.

## Our project example

```vue
<center>
    <v-btn v-if="salaryregfoundList.length > 0" color="success" @click="exportToExcel" class="mr-2" prepend-icon="mdi-file-excel">Excel</v-btn>
    <v-btn v-if="salaryregfoundList.length > 0" color="primary" @click="printReport" prepend-icon="mdi-printer">Print</v-btn>
    <v-btn color="secondary" v-if="salary_Partial_Master && !is_salary_release" style="float: right !important;" @click="getReleasePartialSalary" :loading="fetchloading">Release Partial Salary</v-btn>
</center>
```

## 1. The surrounding `<center>` element

`<center>` is an HTML element traditionally used to center its contents. Here, it wraps the three buttons.

## 2. Excel button

```vue
<v-btn
    v-if="salaryregfoundList.length > 0"
    color="success"
    @click="exportToExcel"
    class="mr-2"
    prepend-icon="mdi-file-excel"
>
    Excel
</v-btn>
```

- `v-btn`: a Vuetify button component.
- `v-if="salaryregfoundList.length > 0"`: displays the button only when the array has at least one item.
- `salaryregfoundList`: the report records array.
- `.length`: reads how many items are in the array.
- `> 0`: checks that the count is greater than zero.
- `color="success"`: applies the Vuetify success theme color.
- `@click="exportToExcel"`: listens for a click and calls the component method `exportToExcel()`.
- `class="mr-2"`: applies a Vuetify margin-right spacing utility.
- `prepend-icon="mdi-file-excel"`: displays the Excel icon before the button text.

For example, if the array contains two records, its length is 2 and the condition is true. If it is empty, its length is 0 and the button is not rendered.

## 3. Print button

```vue
<v-btn
    v-if="salaryregfoundList.length > 0"
    color="primary"
    @click="printReport"
    prepend-icon="mdi-printer"
>
    Print
</v-btn>
```

This button uses the same `v-if` condition as the Excel button. Therefore, both appear only when the report records array contains at least one item.

- `color="primary"`: applies the primary theme color.
- `@click="printReport"`: calls `printReport()` when clicked.
- `prepend-icon="mdi-printer"`: displays a printer icon before the text.

## 4. Release Partial Salary button

```vue
<v-btn
    color="secondary"
    v-if="salary_Partial_Master && !is_salary_release"
    style="float: right !important;"
    @click="getReleasePartialSalary"
    :loading="fetchloading"
>
    Release Partial Salary
</v-btn>
```

### Conditional display with `&&` and `!`

The condition is:

```javascript
salary_Partial_Master && !is_salary_release
```

- `&&` means logical AND. Both sides must be truthy for the complete expression to pass.
- `!` means logical NOT. It reverses a Boolean-like value.
- `salary_Partial_Master` must be truthy.
- `is_salary_release` must be falsy, because the expression checks `!is_salary_release`.

So the button appears only when a partial salary master value is present and salary release has not already been marked as true.

### Inline style

```vue
style="float: right !important;"
```

This applies CSS directly to the button:

- `float: right` moves it toward the right.
- `!important` gives this declaration priority over normal competing declarations.

### Click event

```vue
@click="getReleasePartialSalary"
```

When clicked, Vue calls the component method `getReleasePartialSalary()`.

### Dynamic loading prop

```vue
:loading="fetchloading"
```

- `:` is shorthand for `v-bind:`, which dynamically binds a value to a component prop.
- `loading` is the button prop.
- `fetchloading` is the component data value supplied to that prop.

When `fetchloading` is true, the Vuetify button displays its loading state. When false, it displays its normal state. The script controls when this value changes.

## 5. Understanding the Vue syntax used here

| Syntax | Meaning |
|---|---|
| `v-if` | Conditionally renders or removes an element |
| `@click` | Listens for a click event |
| `:` | Shorthand for dynamic prop binding (`v-bind:`) |
| `&&` | Logical AND; both conditions must pass |
| `!` | Logical NOT; reverses a truthy/falsy value |
| `.length` | Reads an array or string's length |
| `> 0` | Checks whether a number is greater than zero |

## 6. Important difference: `v-if` and `:loading`

These two bindings do different jobs:

- `v-if` decides whether the button is rendered at all.
- `:loading` changes the button's loading appearance while the button remains rendered.

For example, if the `v-if` condition is false, the button is removed from the rendered page. If `loading` is true, the button remains present and shows its loading state.

## 7. How the three buttons behave

1. Excel and Print share the condition `salaryregfoundList.length > 0`.
2. Excel calls `exportToExcel()` when clicked.
3. Print calls `printReport()` when clicked.
4. Release Partial Salary has its own condition: `salary_Partial_Master && !is_salary_release`.
5. Release Partial Salary calls `getReleasePartialSalary()` and displays loading based on `fetchloading`.

The method implementations live in the script section. This lesson focuses on how the template connects the buttons to those methods and values.

## Key takeaways

- A `v-if` condition controls whether a button is rendered.
- `.length > 0` checks whether an array contains at least one item.
- `@click` connects a user click to a component method.
- `&&` requires both conditions to pass.
- `!` reverses a truthy/falsy value.
- `:loading` dynamically binds the loading state to a Vuetify button.
- The same page can use different conditions for different buttons.

## Practice questions

1. Why do the Excel and Print buttons share the same `v-if` condition?
2. What does `salary_Partial_Master && !is_salary_release` require?
3. What does `@click="printReport"` do?
4. What is the difference between `v-if` and `:loading`?

---
*Notes are based on the button template studied from the EduplusCampus Bank Advice Report page. The script methods are referenced by name but are not explained in this lesson.*
