# 06. Importing and Registering Components

This lesson uses the component section of the Raw Data Upload page.

## 1. Imported Vue components

The page imports two local Vue components:

```js
import snackbarComponent from "@/components/Common/SnackbarComponent.vue";
import VButton from "../Common/VButton.vue";
```

A Vue component is a reusable piece of the user interface. A project can define it once and use it in multiple pages.

In this page:
- `snackbarComponent` is the notification component.
- `VButton` is a reusable button component.

The exact appearance and internal behavior of these components are defined in their own `.vue` files.

## 2. Registering the components

The page registers them here:

```js
export default {
  components: { snackbarComponent, VButton },
  // other component options
};
```

Registration makes these imported components available for use in this Vue component's template.

## 3. Importing versus registering

These are two different steps:

- **Importing** brings the component into the current JavaScript file and gives it a local name.
- **Registering** tells Vue that the component is available for use in this component's template.

A component being imported does not, by itself, explain its internal implementation. To understand exactly how `snackbarComponent` or `VButton` works, we would need to inspect its own component file.

## 4. How this connects to the page

The script prepares the components; the template is where the registered components are used. We will connect these two sides when we study the corresponding template code.
