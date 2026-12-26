# FSD-CSE-B

Small, independent examples for practising the DOM, asynchronous JavaScript and React.

## Browser exercises

Open the HTML files locally and use the browser console to inspect the output.

| Entry point | What to try |
| --- | --- |
| [index.html](index.html) and [index2.html](index2.html) | Compare how each page adds a paragraph to the DOM. |
| [htmlfetch.html](htmlfetch.html) | Inspect the table built from a DummyJSON request for 45 users. |
| [js-DOM/hello.html](js-DOM/hello.html) | Follow how the `Book` component in [hello.js](js-DOM/hello.js) uses props. |

The fetch example and the React 18 CDN scripts require internet access.

## Callbacks and promises

Run each example separately with Node.js and compare the order of the console messages.

```bash
node jsasyncwoPromises.js
node jsasynchwPromises.js
```

Both simulate registration, email, login, data retrieval and display using timers. The first passes callbacks between steps. The second awaits a promise at each step.
