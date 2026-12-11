# Topic 06 — API Calls and Dropdown Data

These notes use the `getAllLeadSourceByInstitute()` and `getLinkMaster()` methods from the EduplusCampus Raw Data Upload page.

## 1. Sending the selected organization to the API

Source code:

```js
getAllLeadSourceByInstitute() {
  var formdata = new FormData();
  formdata.append("organization", this.formdata.organization);
  axios.post("RawData/getAllLeadSourceByInstitute", formdata)
```

- `new FormData()` creates a FormData object for the request.
- `formdata.append("organization", ...)` adds a field named `organization`.
- `this.formdata.organization` is the selected organization value stored in the Vue component's data.
- `axios.post(...)` sends the request to the `RawData/getAllLeadSourceByInstitute` endpoint, with the FormData object as its request body.

**Important distinction:** the local variable `formdata` is a FormData object used for this request. `this.formdata` is the Vue data object that holds the page's form values.

## 2. Reading the API response and storing dropdown lists

The method handles the response with `.then()`:

```js
.then((res) => {
  if (res.data.status == "200") {
    this.leadownerlist = res.data.leadowner;
    this.academicyearlist = res.data.academicyearlist;
    this.sourcelist = res.data.leadsource;
    this.formlist = res.data.form;
    this.fromcommunicationlist = res.data.fromcommunicationlist;
    this.listnamelist = res.data.listnamelist;
```

- `res` is the response received by Axios.
- `res.data` contains the response payload.
- The code checks whether `res.data.status` is `"200"`.
- Each assignment stores a list returned by the backend in the corresponding Vue data property.

For example, `this.leadownerlist = res.data.leadowner` stores the returned lead-owner array in `leadownerlist`. It does not select only one item.

## 3. Automatically selecting the first dropdown option

The method then checks the lists and assigns the first item's ID:

```js
if (this.academicyearlist != '') {
  this.formdata.academicyear = this.academicyearlist[0].id;
}
if (this.formlist != "") {
  this.formdata.form = this.formlist[0].id;
}
if (this.sourcelist != '') {
  this.formdata.source = this.sourcelist[0].id;
}
```

- `[0]` accesses the first item in an array.
- `.id` reads the ID property from that item.
- The ID is stored in the matching property inside `this.formdata`.

For example, if the first academic-year item is `{ id: 5, name: "2025-2026" }`, then `this.formdata.academicyear` becomes `5`.

The source uses comparisons such as `list != ''`. These notes explain the code as written; they do not silently replace that condition with a different one.

## 4. Loading the related sub-source list

After setting the initial values, the method calls:

```js
this.getLinkMaster();
```

This calls another method in the same Vue component. Its purpose here is to load sub-source options related to the selected source.

## 5. Understanding .then(), .catch(), and .finally()

The API request also uses these promise handlers:

- `.then((res) => { ... })` handles the response.
- `.catch((error) => { ... })` handles a request error. In this method, it sets `this.dialog = false`.
- `.finally(() => { ... })` runs after the request settles, whether it succeeded or failed. This method also sets `this.dialog = false` there.

So, on success, `.then()` and `.finally()` run. On failure, `.catch()` and `.finally()` run.

## 6. Understanding getLinkMaster()

Source code:

```js
getLinkMaster() {
  let data = { source: this.formdata.source };
  const enc = crypto.encrypt(data);
  axios.post("RawData/getChangedSource", { params: enc })
    .then((res) => {
      if (res.data.status == "200") {
        this.subsourcelist = res.data.subsourcelist;
        if (this.subsourcelist != "") {
          this.formdata.subsource = this.subsourcelist[0].id;
        }
      }
    });
}
```

Step by step:

1. `data` is an object containing the currently selected source ID.
2. `crypto.encrypt(data)` encrypts that object, and the result is stored in `enc`.
3. Axios sends a POST request to `RawData/getChangedSource`, passing the encrypted value inside the `params` property.
4. If the response status is `"200"`, the returned sub-source list is stored in `this.subsourcelist`.
5. If the list has data according to the source's condition, the first sub-source item's ID is assigned to `this.formdata.subsource`.

For example, if `this.formdata.source` is `12`, then before encryption the `data` object is:

```js
{
  source: 12
}
```

The variable `enc` holds the encrypted result, not the original object.

## 7. Key ideas to remember

- Axios sends requests and receives responses from the API.
- API response lists are assigned to Vue data properties so the page can use them.
- `[0].id` means the ID of the first item in a list.
- `.then()` handles the response, `.catch()` handles errors, and `.finally()` runs at the end either way.
- `getLinkMaster()` uses the selected source to request the related sub-source list.

## 8. Understanding check

1. If `this.sourcelist[0].id` is `12`, what is stored in `this.formdata.source`?  
   **Answer:** `12`.

2. If an API request succeeds, which promise handlers run in this code?  
   **Answer:** `.then()` and `.finally()`.

3. If an API request fails, which promise handlers run?  
   **Answer:** `.catch()` and `.finally()`.

4. What does `this.formdata.subsource = this.subsourcelist[0].id` do?  
   **Answer:** It assigns the ID of the first sub-source item as the selected sub-source.

---
*Learning notes based on the EduplusCampus Raw Data Upload page.*
