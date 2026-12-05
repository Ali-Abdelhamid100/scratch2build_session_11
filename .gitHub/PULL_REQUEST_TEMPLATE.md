## Session 11 Mini-Task: Fault-Tolerant REST API Fetcher

### What did you fix?

Briefly describe the changes you made in `Mini-Task/fetch-bug.js`.

### Verification Checklist

* [ ] Worked on a `fix/yourname-fetch-guard` branch, not on `main`.
* [ ] Added `await` before `fetch(url)` and `response.json()`.
* [ ] Wrapped the request in `try { ... } catch (error) { ... }`.
* [ ] Added an `if (!response.ok)` guard that throws an `Error`.
* [ ] **Button 1 (HTTP 200):** UI State is `SUCCESS`, HTTP Status shows `200`, the post renders, and there are no Console errors.
* [ ] **Button 2 (HTTP 404):** the Network tab shows `404`, UI State is `ERROR`, and a red error box explains the failure.
* [ ] **Button 3 (Network failure):** UI State changes from `LOADING...` to `ERROR`, and there is no uncaught Promise rejection in the Console.

### Screenshots

Add a screenshot of the page and DevTools, if available.

### Questions or Problems

Mention anything that blocked you.
