# Scratch2Build – Session 11 (Online)

## Defensive `fetch()`, HTTP Status Guards & DevTools Network

Real APIs fail: IDs go missing, servers crash, connections drop. This session shows how to **call a REST API defensively** with `async` / `await`, `try / catch` and the `response.ok` guard, and how to **diagnose failures in Chrome DevTools**.

> **Week 6 Online Session** — Milestone 2.

---

## Table of Contents

- [Skills Practiced](#skills-practiced)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Session Path](#session-path)
- [Key Idea](#key-idea)
- [Resources](#resources)

---

## Skills Practiced

- Using `async` / `await` to unwrap a `Promise` into a real `Response`
- Understanding why `fetch()` resolves on HTTP `404` / `500` and rejects only on network failure
- Guarding with `if (!response.ok)` and throwing a descriptive `Error`
- Catching failures with `try / catch` so the UI never freezes on `LOADING...`
- Inspecting requests, statuses and errors in the Chrome DevTools **Console** and **Network** tabs

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── Mini-Task/
│   ├── README.md
│   ├── index.html
│   ├── styles.css
│   └── fetch-bug.js
└── Code Examples/
    ├── README.md
    ├── 01-promise-vs-await.js
    ├── 02-http-status-guard.js
    ├── 03-network-failure-try-catch.js
    └── 04-reusable-fetch-helper.js
```

| Folder | Purpose |
| --- | --- |
| [`Mini-Task/`](Mini-Task/) | 15-minute live challenge: fix 3 bugs in `fetch-bug.js` so every request ends in a controlled state |
| [`Code Examples/`](Code%20Examples/) | Live demo code for revision |

## Getting Started

**You need:** Git, VS Code with the Live Server extension, Google Chrome and an internet connection.

```bash
git clone https://github.com/FCAI-E-Club-Tech-Committee/scratch2build_session_11.git
cd scratch2build_session_11
git checkout -b fix/yourname-fetch-guard
code .
```

Open [`Mini-Task/README.md`](Mini-Task/README.md) for the full instructions.

## Session Path

| Order | Topic | Where |
| --- | --- | --- |
| 1 | `fetch()` returns a Promise, `await` unwraps it | [`01-promise-vs-await.js`](Code%20Examples/01-promise-vs-await.js) |
| 2 | HTTP status guard with `response.ok` | [`02-http-status-guard.js`](Code%20Examples/02-http-status-guard.js) |
| 3 | Network failures and `try / catch / finally` | [`03-network-failure-try-catch.js`](Code%20Examples/03-network-failure-try-catch.js) |
| 4 | **Live Mini-Task** (00:35 – 00:50) | [`Mini-Task/`](Mini-Task/) |
| 5 | Reusable fetch helper | [`04-reusable-fetch-helper.js`](Code%20Examples/04-reusable-fetch-helper.js) |
| 6 | Instructor debrief and reference solution (01:05 – 01:25) | Live session |

## Key Idea

```text
fetch(url)
  ├── network failure (DNS, offline)  →  Promise REJECTS     →  caught by catch
  └── any HTTP answer (200, 404, 500) →  Promise RESOLVES    →  you must check response.ok
```

Three rules for every request: **wait** for the promise (`await`), **check** the HTTP status (`response.ok`), **catch** whatever goes wrong (`try / catch`).

## Resources

- [MDN – Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN – `Response.ok`](https://developer.mozilla.org/en-US/docs/Web/API/Response/ok)
- [MDN – `async function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN – `try...catch`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
- [JavaScript.info – Fetch](https://javascript.info/fetch)
- [JavaScript.info – Async/await](https://javascript.info/async-await)
- [Chrome DevTools – Network features reference](https://developer.chrome.com/docs/devtools/network/reference)
