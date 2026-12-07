# 02. Loading Dialog and Conditional Rendering

## What we are learning

When a page is fetching data or preparing itself, it is useful to show the user a loading message. In our project, we studied a Vuetify dialog that displays a message and an animated progress bar.

This lesson introduces some important Vue template features, especially `v-if` and `v-model`.

## Our project example

```vue
<!-- Loading dialog -->
<v-dialog v-if="initloading == true" v-model="initloading" hide-overlay persistent width="300">
    <v-card color="primary" dark>
        <v-card-text>
            Please Wait while Loading..
            <v-progress-linear indeterminate color="white" class="mb-0"></v-progress-linear>
        </v-card-text>
    </v-card>
</v-dialog>
```

## Understanding the code

### 1. The comment

```html
<!-- Loading dialog -->
```

The `<!-- -->` syntax creates an HTML comment. It helps developers understand what the following code is for. It is not displayed as page content.

### 2. The `v-dialog` component

```vue
<v-dialog ...>
```

- `v-dialog` is a Vuetify component used to display dialog or popup content.
- The content between its opening and closing tags is displayed inside the dialog when it is open.

### 3. The `v-if` directive

```vue
v-if="initloading == true"
```

- `v-if` is a Vue directive for conditional rendering.
- Vue checks the expression inside the quotation marks.
- If the expression is true, Vue creates and renders the element.
- If it is false, Vue removes the element from the rendered DOM.

Here, the dialog is rendered only when `initloading` is true.

Because this variable is intended to be a Boolean, the condition can usually be written more simply as:

```vue
v-if="initloading"
```

Both forms check whether the value is truthy; the shorter form is clearer when the variable is already Boolean.

### 4. The `v-model` directive

```vue
v-model="initloading"
```

In this dialog, `v-model` connects the dialog's open/closed state with the `initloading` variable.

- When `initloading` is true, the dialog is open.
- When `initloading` is false, the dialog is closed.
- If the dialog changes its model value, that change is synchronized back to the variable.

This is a form of two-way binding.

**How is it different from `v-if`?**

- `v-if` decides whether the component is created and present in the DOM.
- `v-model` controls the dialog's visibility state.

They are related here, but they are not the same feature. Since both use the same Boolean, `v-if` may be unnecessary for a simple dialog, depending on the intended mounting behavior.

### 5. Other dialog properties

```vue
hide-overlay persistent width="300"
```

- `hide-overlay`: a Vuetify dialog prop that hides the overlay behind the dialog.
- `persistent`: prevents the dialog from being dismissed through the usual outside-click or Escape-key interactions.
- `width="300"`: sets the dialog width to 300 pixels in this usage.

These are Vuetify component props, not Vue directives.

### 6. The card

```vue
<v-card color="primary" dark>
```

- `v-card` is a Vuetify card component used as a content container.
- `color="primary"` applies the application's primary theme color.
- `dark` applies dark styling, typically making the card's content suitable for a darker background.

### 7. The card text

```vue
<v-card-text>
    Please Wait while Loading..
```

`v-card-text` is a Vuetify component/section for the card's text content. The sentence is ordinary text displayed to the user.

### 8. The progress bar

```vue
<v-progress-linear indeterminate color="white" class="mb-0"></v-progress-linear>
```

- `v-progress-linear` displays a horizontal progress indicator.
- `indeterminate` means the exact amount of completed work is unknown, so the bar animates continuously.
- `color="white"` makes the progress indicator white.
- `class="mb-0"` applies the Vuetify spacing utility class that sets the bottom margin to zero.
- The component has no inner content here, so it is written with an opening and closing tag without anything between them.

## Where does `initloading` come from?

The template uses a variable named `initloading`. That variable must be defined in the component's script.

There are two common Vue approaches. These are alternatives; a component normally uses the approach appropriate to its API style.

### Option A: Composition API with `ref`

```javascript
import { ref } from 'vue'

const initloading = ref(true)
```

- `import` brings in functionality from another module.
- `ref` is a Vue function that creates a reactive reference.
- `true` is the initial value.
- In the script, a ref's value is read or changed using `.value`, for example `initloading.value = false`.
- In a Vue template, refs are automatically unwrapped in common template usage, so we write `initloading`, not `initloading.value`.

### Option B: Options API with `data()`

```javascript
data() {
    return {
        initloading: true
    }
}
```

- `data()` is the component option used to provide component data.
- `return` sends the data object back to Vue.
- `{}` creates a JavaScript object.
- `initloading: true` defines a Boolean property with an initial value of true.

Vue makes the returned data reactive, so template updates can respond to changes.

## How the loading flow works

A simplified example of the intended flow:

1. The page starts loading and `initloading` is true.
2. Vue evaluates the template condition and the dialog is shown.
3. The page performs its loading work, such as fetching data.
4. When the work is complete, the component sets `initloading` to false.
5. The dialog closes, and the `v-if` condition also becomes false, so Vue removes the dialog from the DOM.

For example, with Composition API:

```javascript
initloading.value = false
```

The exact place to change this value depends on the page's loading logic.

## Key takeaways

- Vuetify provides ready-made UI components such as dialogs, cards, and progress bars.
- `v-if` conditionally creates or removes an element/component.
- `v-model` synchronizes a component's model state with a variable.
- `persistent` makes the dialog harder to dismiss through normal user interactions.
- `indeterminate` is useful when the total loading time or progress percentage is unknown.
- Vue reactive state allows the UI to update when the state changes.
- In Composition API, use `.value` to access or update a ref in JavaScript; Vue templates unwrap refs automatically.

## Practice questions

1. What happens to the dialog when `initloading` becomes false?
2. What is the difference between `v-if` and `v-model`?
3. Why would we use an indeterminate progress bar while waiting for an API response?
4. When using `ref` in the script, how do we change its value?

---
*Notes are based on the Vuetify/Vue code studied from the EduplusCampus project. The examples are simplified for learning.*
