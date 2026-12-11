# 11. Form Validation and File Upload

This lesson follows the `save()` method in the EduplusCampus Raw Data Upload Vue page.

## 1. Form validation

Before sending anything to the backend, the method checks whether required values are present.

The active validations check:

- Institution: `this.formdata.organization`
- Academic Year: `this.formdata.academicyear`
- List Name: `this.formdata.listname`
- Form: `this.formdata.form`
- File: `this.formdata.file`
- Duplicate List Name: `this.formdata.listNameExists`

For empty required values, the code displays a snackbar message and uses `return` to stop the method. For example:

```js
if (this.formdata.listname == "" || this.formdata.listname == null) {
  this.$refs.snackbar.showSnackbar("#b71c1c", "Please Enter List Name");
  return;
}
```

### Commented-out validations

The Source, Sub-Source, Lead Owner, and Description validation blocks begin with `//`. They are comments, so they do not execute. In the current method, these checks do not block the upload.

## 2. Create a FormData object

```js
var formdata = new FormData();
```

There are two similarly named values to distinguish:

- `this.formdata` is the Vue data object holding the user's form values.
- `formdata` is a new FormData object prepared for the API request.

## 3. Add fields to FormData

```js
formdata.append("academicyear", this.formdata.academicyear);
formdata.append("organization", this.formdata.organization);
formdata.append("listname", this.formdata.listname);
formdata.append("description", this.formdata.description || "");
formdata.append("form", this.formdata.form);
```

`append()` adds a field to FormData. The first argument is the field name sent to the backend; the second is the value from the Vue form.

The expression `this.formdata.description || ""` uses an empty string as a fallback when Description has no truthy value.

The Source, Sub-Source, and Lead Owner append statements are commented out in this method.

## 4. Add the uploaded file

```js
if (
  this.formdata.file instanceof FileList ||
  Array.isArray(this.formdata.file)
) {
  formdata.append("file", this.formdata.file[0]);
} else {
  formdata.append("file", this.formdata.file);
}
```

If the file value is a FileList or an Array, the code appends its first item using `[0]`. Otherwise, it appends the file value directly. This code therefore appends one file.

## 5. Add selected Forms

```js
this.selectedForms.forEach((form) => {
  formdata.append("selectedForms", form);
});
```

`forEach()` visits each item in `selectedForms`. Each item is appended under the `selectedForms` field name.

## 6. Send the upload request

```js
this.uploading = true;
axios.post("RawData/uploadRawDataExcel", formdata)
```

The code sets `uploading` to `true` and sends a POST request to `RawData/uploadRawDataExcel`, passing the prepared FormData.

## 7. Handle the API response

### Successful response

When `res.data.status == "200"`, the code:

- Stores the status in `this.status`.
- Stores returned successful records in `this.successlist`.
- Stores returned failed records in `this.failedlist`.
- Displays a green snackbar using the message from `res.data.msg`.
- Sets `this.uploading` to `false`.

### Response with a non-200 status

The `else` block still stores the returned success and failed lists, closes the dialog, displays a red snackbar using the backend message, and sets `uploading` to `false`.

### Request error: `.catch()`

`catch()` handles a failed Axios request. In this code it closes the dialog and resets `uploading` to `false`. It does not display a snackbar in this block.

### After the request: `.finally()`

`finally()` runs after the request finishes, whether it succeeds or fails. Here it closes the dialog and resets `uploading` to `false`.

| Method | Purpose in this code |
|---|---|
| `.then()` | Handles the API response |
| `.catch()` | Handles request errors |
| `.finally()` | Runs after either outcome |

## Complete flow

1. Validate required fields and check for a duplicate list name.
2. Create a FormData object.
3. Append form fields.
4. Append the selected file.
5. Append each selected Form.
6. Set the uploading state and send the POST request.
7. Process the response or request error, then reset the loading state.

## Key things to remember

- `return` stops the save method when a validation fails.
- Commented-out code beginning with `//` does not execute.
- `this.formdata` and `formdata` are different objects.
- `append()` adds values to the FormData object.
- `.then()`, `.catch()`, and `.finally()` have different roles in the request lifecycle.
