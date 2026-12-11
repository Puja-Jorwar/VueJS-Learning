# 07. Understanding data() in Vue

This lesson uses the `data()` function from the Raw Data Upload page in the EduplusCampus project.

## 1. What is data()?

In a Vue Options API component, `data()` is a function that returns an object containing the component's data.

The page uses this data to keep track of information such as:
- Whether an upload is in progress.
- Which organization or academic year is selected.
- The values entered into the form.
- Successful and failed upload records.

## 2. Why does data() return an object?

Example from the page:

```js
data() {
  return {
    uploading: false,
    sidebarMenu: true,
    search: "",
    academicyearlist: [],
    organizationlist: []
  };
}
```

- `data()` is a function.
- `return` gives an object back from that function.
- The object contains named properties that the component uses.
- Vue makes the returned data reactive, so updates can be reflected in the template.

## 3. Common data types in this page

### Boolean

```js
uploading: false,
sidebarMenu: true,
toggleMini: false,
```

A Boolean has one of two values: `true` or `false`. For example, `uploading` can be set to `true` while a file is being uploaded and set back to `false) when the operation finishes.

### String

```js
search: "",
status: "",
```

A string stores text. An empty string (`""`) means no text has been entered yet.

### Array

```js
academicyearlist: [],
organizationlist: [],
sourcelist: [],
successlist: [],
failedlist: [],
```

An array stores a list of values or records. An empty array (`[]`) starts with no items. The page later fills these lists with data, including API response data.

### Object

The page groups related form fields inside `formdata`:

```js
formdata: {
  listname: "",
  organization: null,
  form: null,
  description: "",
  source: null,
  subsource: null,
  file: null,
  academicyear: null,
  leadowner: null,
  listNameExists: false,
},
```

An object stores related properties under one variable. Here, each property represents a value associated with the upload form.

## 4. Understanding this

Methods in this Options API component access the component's data using `this`.

Examples from the page:

- `this.uploading` refers to the `uploading` property.
- `this.formdata` refers to the form object.
- `this.formdata.listname` refers to the `listname` property inside that object.

## 5. Key points

| Syntax | Meaning |
| --- | --- |
| `false` / `true` | Boolean |
| `""` | Empty string |
| `[]` | Empty array |
| `{}` | Empty object |
| `this.property` | Access a component data property |
| `this.formdata.listname` | Access a property inside the form object |

## 6. Knowledge check

For the following declarations:

```js
organizationlist: [],
formdata: {
  listname: "",
  organization: null
}
```

The correct answer is **B**: `organizationlist` is an array, and `formdata` is an object.

