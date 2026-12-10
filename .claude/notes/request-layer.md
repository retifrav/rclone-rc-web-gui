# Request layer — the adapter's two-argument `.then()`

Supporting notes for the **Request layer** section of `CLAUDE.md`.

## Why the adapter must stay `.then(fn, function() {})`

It must never become `.then(fn).catch(…)`. `fn` is called from inside the chain, so a `.catch()` also captures every exception thrown by `fn` and by everything it calls, and reports it as a failed request.

That is measured, not theoretical: forcing a `TypeError` inside `updateCompletedTransfers()` (by answering `/core/transferred` with `{"transferred": null}`, which gets past its `=== undefined` guard) is reported **once** with the correct stack under the two-argument form and **not at all** — zero reports — under `.then(fn).catch(noop)`. The two-argument form does not invoke its rejection handler for throws from its own fulfillment handler, which is the whole reason it is spelled that way.

## The one behavioural cost, also measured

A throw inside a callback is now an *unhandled promise rejection* rather than an uncaught exception, so Chromium labels it `Uncaught (in promise)` instead of `Uncaught` and the stack loses its trailing `xhr.onload` frame. The error, its message and the frame that actually matters (`updateCompletedTransfers@transfers.js:104`) are identical, and nothing in this project hooks `window.onerror`, so no diagnostics are lost.

If exact parity is ever wanted it takes `queueMicrotask()` around the `fn` call, which was judged not worth the indirection.

## Why every request is JSON — the deployment matrix (2026-12-10)

rclone v1.76.1 refuses browser POSTs it cannot tell are same-origin, unless they are `application/json` (see `.claude/notes/rc-api-verification.md` for the commit). The GUI was driven in `chromium-headless-shell` through ten deployments, against the container's v1.76.0 and a checksum-verified v1.76.1, each time waiting for the footer's rclone version and the remotes, listing a folder, then queueing a file copy through to its `OK` row and checking the file landed. Every rc request's status, and the `Sec-Fetch-Site`/`Origin` the browser actually sent, came off the DevTools protocol — those headers appear in `Network.requestWillBeSentExtraInfo`, not in `requestWillBeSent`. "Bodyless" is the GUI before the change (`xhr.send()` with no `Content-Type` for the five calls without parameters), "JSON" is after it, run from the real compiled `src/`.

| Deployment | `Sec-Fetch-Site` | v1.76.0, bodyless | v1.76.1, bodyless | both, JSON |
|---|---|---|---|---|
| `rcd --rc-no-auth` on `127.0.0.1`, same origin | `same-origin` | works | works | works |
| `rcd --rc-user/--rc-pass`, `login_token`, same origin | `same-origin` | works | works | works |
| page on `localhost`, API on `127.0.0.1`, `--rc-allow-origin http://localhost:5572` (the README's CORS section) | `cross-site` | works | works | works |
| `rclone gui` | `same-site` | works | works | works |
| `rclone gui --rc-baseurl /rc` | `same-site` | works | works | works |
| `rclone gui --no-auth --api-addr 127.0.0.1:5572` | `same-site` | works | works | works |
| `rcd` on a LAN address, reached directly, with auth (the Docker image on a mapped port) | absent | works | works | works |
| the README's NGINX setup: LAN address, `proxy_pass http://localhost:8004/`, `--rc-allow-origin http://<ip>:8080` | absent | works | works | works |
| the same without `--rc-allow-origin` | absent | works | **403** | works |
| `--rc-allow-origin http://<ip>:80`, as the Docker entrypoint spells port 80, behind NGINX on port 80 | absent | works | **403** | works |

- **In both 403 rows exactly the five bodyless calls were refused** and `/options/get`, which already had a JSON body, answered 200. The message was `refusing request: cross-origin request detected, and/or browser is out of date: Sec-Fetch-Site is missing, and Origin does not match Host`: NGINX's default `proxy_pass` replaces `Host` with the upstream's address (`localhost:8004`, `127.0.0.1:8004`), while the page's origin is the LAN address.
- **`Sec-Fetch-Site` is absent for every LAN-address row**, while every loopback row has it, which is the fetch metadata spec sending it only to potentially trustworthy URLs. That was measured in Chromium only. Firefox, the one browser this project is tested in, follows the same spec but was not run.
- **The trusted origin is an exact string match** (`AddTrustedOrigin`): `http://<ip>:80` never equals the `http://<ip>` a browser sends, and a trailing slash makes rclone log `--rc-allow-origin "…/" is not a valid origin` and trust nothing at all. Both were also measured with `curl` against v1.76.1, along with `Sec-Fetch-Site: same-origin` passing even with `Origin` and `Host` mismatched, which is why an HTTPS deployment passes whatever `--rc-allow-origin` says.
- **Rejected alternatives.** Documentation alone, because both broken rows worked before v1.76.1 and an existing deployment would break on an rclone upgrade with nothing changed on its side. Advising `--rc-allow-origin "*"`, which turns the check off, but also makes CORS accept any origin, which rclone's own docs call a security risk on an authenticated server.
- **The cost**: in a cross-origin setup without auth (`rclone gui --no-auth`) the five calls now need a CORS preflight, which rclone lets the browser cache for a day (`Access-Control-Max-Age: 86400`). With auth they were preflighted already, because of the `Authorization` header. Same-origin setups send no preflight either way.

## Why XHR rather than `fetch`

Only *synchronous* XHR is deprecated, `fetch` buys nothing measurable for small JSON POSTs, and `xhr.upload.onprogress` has no cheap `fetch` equivalent should browser→remote upload ever be added.

## Why no logging in the `rez === null` guards

`requestRclone` has already written the status code (and rclone's `error` message, for any status whose body is `application/json`) to the console before the callback runs. A transport failure logs in `xhr.onerror`, rejects, and is absorbed by the adapter's empty rejection handler without ever invoking the callback, so `null` is the only bad value that can arrive.
