# Mini-Task – Fault-Tolerant REST API Fetcher

A **15-minute live diagnostic** (00:35 – 00:50). A page calls a public REST API with `fetch()`, but the code is broken in three ways. Repair `fetch-bug.js` so a valid request renders data, while an HTTP 404 and a dead network each end in a clear, controlled error state.

---

## Table of Contents

- [What You Will Practice](#what-you-will-practice)
- [Mission](#mission)
- [Files](#files)
- [Before You Start](#before-you-start)
- [Step 1 – Clone and Create a Branch](#step-1--clone-and-create-a-branch)
- [Step 2 – Launch the Page and Open DevTools](#step-2--launch-the-page-and-open-devtools)
- [Step 3 – Inspect the Bugs](#step-3--inspect-the-bugs)
- [Step 4 – Repair fetch-bug.js](#step-4--repair-fetch-bugjs)
- [Step 5 – Verify and Report](#step-5--verify-and-report)
- [Done Checklist](#done-checklist)
- [Stuck?](#stuck)

---

## What You Will Practice

- Using `async` / `await` so you work with a real `Response`, not a pending `Promise`
- Guarding against HTTP errors with `response.ok`
- Catching network failures with `try / catch`
- Reading requests and statuses in Chrome DevTools (**Console** and **Network**)

## Mission

In production, external APIs fail all the time: a bad resource ID (`404 Not Found`), a server crash (`500 Internal Server Error`) or a dropped connection.

By default, `fetch()` does **not** throw when the server answers `404` or `500`. It only **rejects** when the network itself fails. Your job is to make all three test buttons behave predictably.

## Files

| File | What it is | Do you edit it? |
| --- | --- | --- |
| `index.html` | Pre-built inspector page with 3 test buttons and a status bar | No |
| `styles.css` | Dark-theme styling, including the green `.success-box` and red `.error-box` | No |
| `fetch-bug.js` | The `loadPost(url)` function with **3 intentional bugs** | **Yes** |

The three buttons call these endpoints:

| Button | URL | Expected server behavior |
| --- | --- | --- |
| 1. Fetch Valid Post | `https://jsonplaceholder.typicode.com/posts/1` | HTTP `200` with JSON |
| 2. Fetch Missing Post | `https://jsonplaceholder.typicode.com/posts/999999` | HTTP `404` |
| 3. Simulate Network Failure | `https://invalid-domain.scratch2build.local/posts/1` | No response (DNS failure) |

## Before You Start

- [VS Code](https://code.visualstudio.com/) with the **Live Server** extension
- Git
- Google Chrome (for DevTools)
- An internet connection (the page calls a public API)

---

## Step 1 – Clone and Create a Branch

```bash
git clone https://github.com/FCAI-E-Club-Tech-Committee/scratch2build_session_11.git
cd scratch2build_session_11
git checkout -b fix/yourname-fetch-guard
code .
```

Replace `yourname` with your own name, for example `fix/sara-fetch-guard`. Never work directly on `main`.

## Step 2 – Launch the Page and Open DevTools

1. In VS Code, right-click `Mini-Task/index.html` → **Open with Live Server** (or open the file directly in Chrome).
2. Press `F12` to open Chrome DevTools.
3. Keep two panels ready:
   - **Console** for errors and logs
   - **Network → Fetch/XHR** for every request and its HTTP status

> Open DevTools **before** you click a button. The Network tab only records requests made while it is open.

## Step 3 – Inspect the Bugs

Click all three buttons and watch the **UI State** and **HTTP Status** fields, the output panel, the Console and the Network tab.

Before you change any code, answer these for yourself:

- What does the page show after each click? Does it ever leave `LOADING...`?
- What error does the Console print, and on which line of `fetch-bug.js`?
- What does the Network tab show for Button 2? Did the request fail, or did the server simply answer `404`?
- What do you get if you add `console.log(response)` right after the `fetch(url)` line?

## Step 4 – Repair `fetch-bug.js`

1. Add `await` before `fetch(url)` and before `response.json()`.
2. Wrap the asynchronous request in a `try { ... } catch (error) { ... }` block.
3. Immediately after `await fetch(url)`, check `if (!response.ok)` and `throw` a descriptive `new Error(...)` that includes `response.status`.
4. Inside `catch (error)`:
   - set `uiStateEl.textContent = "ERROR"`
   - render the error message inside a `<div class="error-box">`

Each bug maps to one rule: **wait** for the promise, **check** the HTTP status, **catch** whatever goes wrong.

## Step 5 – Verify and Report

Run the checklist below. When all three buttons pass, commit your fix on your branch:

```bash
git add Mini-Task/fetch-bug.js
git commit -m "fix: add await, response.ok guard and try/catch to fetch-bug.js"
```

Then type **`DONE`** in the Session 11 meeting chat.

---

## Done Checklist

All three must pass.

| Test action | Expected UI and Chrome DevTools behavior |
| --- | --- |
| **Button 1** (HTTP 200) | UI State becomes `SUCCESS`, HTTP Status shows `200`, and the post title and body render inside the green box with **zero Console errors** |
| **Button 2** (HTTP 404) | The Network tab logs `404`, your `if (!response.ok)` guard throws, UI State switches to `ERROR`, and a red `.error-box` explains the HTTP 404 failure |
| **Button 3** (Network failure) | `catch (error)` catches the failed DNS/network request cleanly, UI State switches from `LOADING...` to `ERROR`, and **no uncaught Promise rejection** appears in the Console |

- [ ] All three rows above pass
- [ ] You worked on a `fix/yourname-fetch-guard` branch, not on `main`
- [ ] You edited only `fetch-bug.js`

> **Red lines in the Console are normal for Buttons 2 and 3.** Chrome itself logs `Failed to load resource: ... 404` and `net::ERR_NAME_NOT_RESOLVED` for any failed request. That is not your code. What must **not** appear is a line starting with `Uncaught`.

## Stuck?

| Symptom | Where to look |
| --- | --- |
| `TypeError: response.json is not a function` | What does `fetch()` return when you do not `await` it? Log it and read what type it is |
| The page stays on `LOADING...` forever | Open the Console. Which line throws before the code reaches `UI State = SUCCESS`? |
| HTTP Status is blank or shows `undefined` | You are reading `.status` from something that is not a `Response` yet |
| Button 2 shows `SUCCESS` with an empty or `undefined` post | `fetch()` resolves on a 404. Which `Response` property tells you the status was outside 200–299? |
| `Uncaught (in promise) TypeError: Failed to fetch` | What wraps the request? Where does a rejected promise land? |
| Button 1 stopped working after your changes | Check that `await response.json()` sits **inside** the `try` block, after the `ok` check |
| Changes do not appear | Save the file, then hard refresh (`Ctrl + F5`). If you opened the file directly, reload it |

Still stuck? Ask in the live chat or in Discord `#technical-support` with your code snippet and a screenshot of the Console.
