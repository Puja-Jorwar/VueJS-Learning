# Topic 05 — Methods and Event Handling

These notes use methods from the EduplusCampus Raw Data Upload page.

## 1. What is a method?

A method is a function defined inside the Vue component's `methods` section. It contains instructions that can be run when called.

## 2. Method: toggleSidebar()

Source code:

```js
toggleSidebar() {
  this.toggleMini = !this.toggleMini;
},
```

The `toggleMini` property is declared in `data()` with an initial value of `false`.

- `toggleSidebar` is the method name.
- `this.toggleMini` accesses the component's `toggleMini` data property.
- `!` reverses a Boolean value.
- Each call switches the value: `false` to `true`, or `true` to `false`.

## 3. Method: showSnackbar(clr, msg)

Source code:

```js
showSnackbar(clr, msg) {
  this.snackbar = true;
  this.color = clr;
  this.snackbar_msg = msg;
},
```

This method accepts two parameters:

- `clr`: the color value passed into the method.
- `msg`: the message text passed into the method.

For example, a call like:

```js
this.showSnackbar("red", "Please select a file");
```

passes `"red"` into `clr` and `"Please select a file"` into `msg`. The method then sets `this.snackbar` to `true`, assigns the color to `this.color`, and assigns the message to `this.snackbar_msg`.

**Source note:** The shown `data()` object does not declare `snackbar`, `color`, or `snackbar_msg`. These assignments appear in the method, but their declarations are not visible in the shown data object.

## 4. Click events and methods

In Vue templates, `@click` is an event listener that can call a method. For example:

```vue
<v-btn @click="toggleSidebar">
  Toggle Sidebar
</v-btn>
```

This is an illustrative example of the Vue event syntax; it is not a claim that this exact button markup appears in the supplied page template.

## 5. Understanding check

1. If `toggleMini` is `true`, what does `this.toggleMini = !this.toggleMini` make it?  
   **Answer:** `false`.

2. If the method is called as `this.showSnackbar("red", "Please select a file")`, what is stored in `this.snackbar_msg`?  
   **Answer:** `"Please select a file"`.

---
*Learning notes based on the EduplusCampus Raw Data Upload page.*
