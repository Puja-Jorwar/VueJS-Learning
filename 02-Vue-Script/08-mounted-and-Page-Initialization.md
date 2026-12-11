# Topic 04 — mounted() and Page Initialization

## 1. What is mounted()?

In Vue, `mounted()` is a lifecycle hook. Vue calls it automatically after the component has been mounted in the DOM.

You do not call this hook by clicking a button, and the backend API does not call it.

## 2. How it appears in the EduplusCampus page

```js
mounted() {
  this.init();
},
```

This means that when Vue has mounted this page, it runs the `mounted()` hook. The hook then calls `this.init()`.

## 3. What does init() do?

In this page, `init()` begins by making an API request:

```js
init() {
  axios.post("RawData/getDataFilter")
    .then((res) => {
      if (res.data.status == "200") {
        this.organizationlist = res.data.organizationlist;
        this.subsourcelist = res.data.subsourcelist;
        this.leadownerlist = res.data.leadowner;

        if (this.organizationlist != "") {
          this.formdata.organization = this.organizationlist[0].id;
        }

        this.getAllLeadSourceByInstitute();
      } else {
        console.log("ERROR in API call");
      }
    })
    .catch((error) => {
      window.console.log(error);
      this.message = "Something went wrong";
    });
},
```

Step by step:

1. `axios.post("RawData/getDataFilter")` sends a POST request to the API endpoint.
2. `.then((res) => { ... })` handles the response when the request succeeds.
3. The code checks whether `res.data.status` is `"200"`.
4. If successful, it stores returned lists in Vue data properties: `organizationlist`, `subsourcelist`, and `leadownerlist`.
5. If the organization list is not empty, it selects the first organization's ID and stores it in `formdata.organization`.
6. It then calls `getAllLeadSourceByInstitute()` to continue loading the page's related dropdown data.
7. `.catch(...)` handles a request error by logging it and setting an error message.

## 4. Understand the flow

```text
Vue mounts the component
        |
        v
Vue automatically calls mounted()
        |
        v
mounted() calls this.init()
        |
        v
init() sends the getDataFilter API request
        |
        v
On success: save returned lists and select first organization
        |
        v
Call getAllLeadSourceByInstitute()
```

If the request fails, the `catch()` block handles the error instead.

## 5. Important terms

- **Lifecycle hook:** A Vue function that runs at a particular stage in a component's life.
- **mounted():** The lifecycle hook Vue calls after mounting the component.
- **this.init():** A normal method call made from the mounted hook.
- **API request:** The request sent by `axios.post()` to retrieve data from the server.

## 6. Understanding check

**Question:** When the page opens and Vue has mounted the component, who automatically calls `mounted()`?

- A. The user must click a button.
- B. Vue automatically calls it after the component is mounted.
- C. The backend API calls it.

**Correct answer: B.** Vue automatically calls the lifecycle hook. In this page, the hook then calls `this.init()`.

---
*Learning notes based on the EduplusCampus Raw Data Upload page.*
