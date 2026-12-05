# Code Examples – `fetch()`, HTTP Status Guards & try/catch

The live demo files from Session 11, for revision after the session.

---

## Table of Contents

- [Files](#files)
- [How to Run](#how-to-run)
- [1. Promise vs. await](#1-promise-vs-await)
- [2. HTTP Status Guard](#2-http-status-guard)
- [3. Network Failure and try-catch-finally](#3-network-failure-and-try-catch-finally)
- [4. Reusable Fetch Helper](#4-reusable-fetch-helper)
- [DevTools Network Cheat Sheet](#devtools-network-cheat-sheet)

---

## Files

| # | File | Topic | Runs in |
| --- | --- | --- | --- |
| 1 | `01-promise-vs-await.js` | `fetch()` returns a Promise, `await` unwraps it | DevTools Console |
| 2 | `02-http-status-guard.js` | `fetch()` resolves on 404, `response.ok` | DevTools Console |
| 3 | `03-network-failure-try-catch.js` | Rejected requests, `try / catch / finally` | DevTools Console |
| 4 | `04-reusable-fetch-helper.js` | One helper for every request | DevTools Console |

## How to Run

1. Open any page through Live Server (for example `Mini-Task/index.html`).
2. Press `F12` and open the **Console** and **Network → Fetch/XHR** tabs.
3. Copy the code **one step at a time** and press `Enter`. The Console supports top-level `await`.
4. Refresh the page between files, because files can reuse the same variable names.

If Chrome blocks pasting, type `allow pasting` in the Console first. You need an internet connection, because the examples call a public API.

---

## 1. Promise vs. await

| Expression | What you get |
| --- | --- |
| `fetch(url)` | A `Promise` (`Promise {<pending>}`). It has no `.status` yet |
| `await fetch(url)` | A `Response` with `status` and `ok` |
| `response.json()` | **Another** `Promise` |
| `await response.json()` | The parsed JavaScript object |

> `await` only works inside an `async` function, or at the top level of the DevTools Console.

## 2. HTTP Status Guard

`fetch()` only **rejects** when the network fails. Any HTTP answer, even `404` or `500`, makes the Promise **resolve**.

| What happened | The `fetch()` Promise | `response.ok` |
| --- | --- | --- |
| Server answers `200` | Resolves | `true` |
| Server answers `404` or `500` | Resolves | `false` |
| DNS failure or offline | **Rejects** with a `TypeError` | No response exists |

`response.ok` is `true` only for statuses `200` to `299`. Guard against the rest yourself:

```text
if (!response.ok) → throw new Error(...)
```

## 3. Network Failure and try-catch-finally

| Block | Runs when |
| --- | --- |
| `try` | Always first |
| `catch (error)` | Something throws inside `try`: a rejected request **or** your own `throw` |
| `finally` | Always, after `try` and `catch`. Good for resetting UI state |

| Kind of failure | How it reaches `catch` | `error.message` |
| --- | --- | --- |
| Network failure | `fetch()` rejects with a `TypeError` | `Failed to fetch` |
| HTTP error (`404`, `500`) | Your `throw new Error(...)` | Your own message |

> A rejected Promise with no `catch` appears in the Console as `Uncaught (in promise)`.

## 4. Reusable Fetch Helper

Put the three rules in **one** function so every request is safe: **wait** (`await`), **check** (`response.ok`), **catch** (`try / catch`).

| Tool | What it does |
| --- | --- |
| A helper that returns parsed JSON or throws | Keeps the guard in one place instead of repeating it |
| `Promise.allSettled()` | Waits for **all** requests and never throws. Each result is `fulfilled` or `rejected` |
| `console.table()` | Prints the outcomes of several requests as a table |

## DevTools Network Cheat Sheet

| Where | What to look for |
| --- | --- |
| **Network → Fetch/XHR** filter | Shows only `fetch()` and XHR requests |
| **Status** column | The HTTP status of each request (`200`, `404`) |
| A failed request | Red row, Status `(failed)`, error `net::ERR_NAME_NOT_RESOLVED` |
| Click a request → **Headers** | Request URL, method and Status Code |
| Click a request → **Response** or **Preview** | The body the server sent back |
| **Console** | Your errors. `Uncaught (in promise)` means a rejection nobody caught |
