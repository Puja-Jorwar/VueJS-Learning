# 05. Script Section, Imports, and Component Structure

This lesson uses the Raw Data Upload page from the EduplusCampus project.

## 1. What is the `<script>` section?

A Vue page commonly has two important parts:

- **Template:** describes what the user sees, such as buttons, forms, dropdowns, and tables.
- **Script:** contains the logic behind the page, such as variables, API calls, and button actions.

For example, the template can display an Upload button, while the script contains the function that sends the selected file to the backend.

## 2. What are imports?

The Raw Data Upload page begins with these imports:

```js
import axios from "axios";
import * as XLSX from "xlsx";
import snackbarComponent from "@/components/Common/SnackbarComponent.vue";
import crypto from "@/plugins/crypto";
import jsPDF from "jspdf";
import "jspdf-autotable";
import VButton from "../Common/VButton.vue";
```

An import makes functionality from another package or file available in this script.

| Import | Purpose in this page |
| --- | --- |
| `axios` | Sends HTTP requests to backend APIs. |
| `XLSX` | Helps create Excel files. |
| `snackbarComponent` | Provides notification messages. |
| `crypto` | Provides the project's encryption functionality. |
| `jsPDF` | Creates PDF documents. |
| `jspdf-autotable` | Adds table support to PDF documents. |
| `VButton` | Imports a reusable button component. |

The `@` in an import path is commonly configured as an alias for the project's `src` directory. The exact alias configuration belongs to the project setup.

## 3. What is `export default`?

The script contains:

```js
export default {
  // Vue component options
};
```

This exports the Vue component's main options object. It is where this page defines its registered components, data, lifecycle hooks, and methods.

## 4. Learning flow

At a high level, the page's script is organized like this:

1. Import the tools and components it needs.
2. Export the Vue component options.
3. Register components.
4. Define page data.
5. Define lifecycle hooks and methods.

We will study each of these parts separately in later lessons.
