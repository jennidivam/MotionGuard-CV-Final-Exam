06 · Troubleshooting with Chrome DevTools

Status: research only, nothing reproduced · Labels: Sourced / Design choice / Verify

Use this as a symptom → check → fix guide. Where a step comes from Chrome's documentation it is marked Sourced. Everything else is general debugging practice or my inference.

1. OpenCV.js or Wasm fails to load
Symptom	Where to look	Likely causes	Fix
"cv is not defined" or the worker never sends ready	Network tab: find opencv.js	404 (wrong path), blocked by CSP, still downloading (large file)	Fix the path (paths in a worker resolve relative to the worker's URL, not the page), wait for the full download, check CSP
Console shows a CSP violation	Console	Your Content-Security-Policy blocks script, worker, or Wasm compile	Adjust the CSP (see 05); try Content-Security-Policy-Report-Only first
TypeError mentioning MIME type for a .wasm	Network → file → Response Headers	Sourced: instantiateStreaming rejects any response whose type is not exactly application/wasm (W3C spec)	Add the Content-Type rule in _headers
importScripts error / NETWORK_ERROR in the worker	Console (select the worker context)	Sourced: if importScripts() cannot load a script, NETWORK_ERROR is thrown and later code does not run (MDN)	Check the URL and status code of opencv.js in Network
cv.Mat is not a constructor right after load	Console	Using cv before the runtime finished initializing, or cv is still a Promise	Sourced: wait for onRuntimeInitialized or await cv per the OpenCV.js tutorial (docs)
Works locally, fails on Netlify	Network + Headers	Wrong MIME, wrong case in file name (Linux hosts are case-sensitive), file missing from the upload	Compare the curl -I output with expectations; check the deployed file list
A function like cv.absdiff is "not a function"	Console: typeof cv.absdiff	The OpenCV.js build does not expose it	See the function check in 01

Tips:

Tick Disable cache (Network tab, DevTools open) while debugging so you test the latest files.
The worker has its own console context. In the Console, use the JavaScript context dropdown (top of the Console) to switch to the worker. Verify the exact menu wording in your Chrome version.
2. A stuck or silent worker
Symptom	Check	Fix
UI says "Loading OpenCV…" forever	Did the worker ever post ready? Is there a red error in the worker context?	Add a watchdog timeout (see 03); on timeout, show an error and recreate the worker
Frames sent, no results	Is inFlight stuck at true? Did the worker throw inside onmessage?	Wrap the worker's handler in try/catch and always postMessage an error or result; reset inFlight in a finally
Page fine, CPU fan loud	Performance panel recording: is the worker thread busy continuously?	Lower the frame rate or processing size; confirm backpressure (do not queue frames)
Need to restart cleanly	n/a	Sourced: worker.terminate() kills the worker thread immediately (MDN); then create a new Worker and re-send init
Errors disappear	worker.onerror, worker.onmessageerror handlers missing	Sourced: runtime errors in a worker invoke the worker's onerror handler (MDN above); surface them in the UI

Verify: DevTools also lists dedicated workers as separate threads in the Sources panel (and Chrome has an inspect-workers page). I did not retrieve documentation for those UI paths this session, so confirm them in your own Chrome before screenshotting them for your write-up.

3. IndexedDB errors

Sourced (Chrome DevTools docs): open Application → IndexedDB to see databases (origin and version), object stores, rows, indexes, "Total entries," and "Key generator value." The panel does not live-update (use the Refresh buttons). Rows are not editable in the panel, but you can edit data by running code in DevTools Snippets. You can delete one row, Clear object store, Delete database, or use the Clear storage pane (check IndexedDB, click Clear site data). Source: Chrome DevTools: View and change IndexedDB data

Error or symptom	Meaning (general IndexedDB knowledge, Verify in MDN)	Fix
VersionError on open	You requested a version lower than the stored one	Use the right version or delete the database in DevTools during development
Open request blocked	Another tab holds the old version open	Close other tabs; handle versionchange by closing the connection (Sourced pattern: W3C spec)
NotFoundError about an object store	You created the store in code but never bumped the version, so upgradeneeded did not run	Increase the version and add the store in onupgradeneeded; or delete the DB while developing
TransactionInactiveError	A request was made after the transaction auto-closed (usually after an unrelated await)	Create Blobs and finish other async work before opening the transaction
ConstraintError	Duplicate key or a unique-index violation	Use put instead of add, or fix the key
DataCloneError	A value that cannot be structured-cloned was stored (for example, a function or a cv.Mat wrapper)	Store plain objects and Blobs only
QuotaExceededError	Sourced: web.dev shows catching this name when storage is full	Prune old events/snapshots, lower snapshot size, tell the user (web.dev)
Data "disappeared"	Eviction under storage pressure, private window, or the user cleared site data	Sourced: best-effort storage can be evicted (MDN); offer persist() and Export
Panel shows stale rows	Panel is not live	Click Refresh database
4. Memory leaks
Where leaks can occur
JavaScript heap / DOM: forgotten object URLs, growing arrays of frames or events, detached DOM nodes, duplicate event listeners.
Wasm heap (OpenCV Mats): the common leak in this project. See 03.
Camera stream: tracks not stopped (see 02).
Chrome tools (Sourced)

From Chrome's "Fix memory problems" guide:

Task Manager (Shift+Esc, or More tools → Task manager): right-click the header and enable JavaScript memory. The Memory footprint column is OS memory (DOM nodes live there); the JavaScript memory column is the JS heap. A value that keeps rising suggests growth or a leak.
Performance panel with the Memory checkbox enabled records a timeline of JS heap, documents, DOM nodes, listeners, and GPU memory. Press the collect-garbage button first so the baseline is clean. If the JS heap ends higher than where it began, that is a leak pattern.
Memory panel → Heap snapshot: shows how memory is distributed among JS objects and DOM nodes; type Detached in the class filter to find detached DOM trees (nodes removed from the page but still referenced by JavaScript).
Memory panel → Allocations on timeline: record, perform the suspect action, stop. Blue bars are new allocations that are candidates for leaks.
Allocation sampling: shows allocation by JavaScript function with low overhead, and if there is a worker on the page you can pick it as the profiling target from the JavaScript VM instance selector.

Sources: Chrome DevTools: Fix memory problems, Chrome DevTools: Memory panel overview

Important limitation (my inference, Verify)

The OpenCV pixel data for a cv.Mat lives in WebAssembly memory, not the JavaScript heap. JS heap snapshots will mostly show small wrapper objects, so a heap snapshot may understate an OpenCV leak. Task Manager's total tab/process memory and your own live-Mat counter are better first signals. To check this claim on your build, deliberately create 1,000 Mats without deleting them and compare what the JS heap vs Task Manager show. This is a good experiment to include in your write-up as evidence.

A leak test procedure (Design choice)
Open Task Manager and note the tab's memory.
Click Start and let MotionGuard run for 2 minutes with motion in front of the camera.
Check the dev counter: liveMats should be roughly constant (see the counter in 03).
Click Stop; wait 10 s. Memory should flatten or fall. If you also call worker.terminate() on Stop and memory drops sharply, the Wasm heap was holding allocations until the worker died.
Repeat Start/Stop five times. Memory should not stair-step upward each cycle.
In the Memory panel, take a heap snapshot before and after, search for Detached, and check that your canvases and video elements are not retained.
Common leak causes in this app
A Mat created per frame and missing from the cleanup list (the most common).
contours.get(i) results not deleted.
The previous-frame Mat replaced without deleting the old one.
URL.createObjectURL without revokeObjectURL for event thumbnails.
Adding a new ended or click listener on every Start without removing the old one.
An ever-growing in-memory array of events instead of reading from IndexedDB.
5. Quick console checks
js
// ILLUSTRATIVE, UNTESTED
// Is the camera released?
stream?.getTracks().map(t => t.readyState);          // expect ["ended"] after Stop (stream may be null)

// What's in storage?
await navigator.storage.estimate();                  // { usage, quota }
await navigator.storage.persisted();                 // true/false

// List databases (supported in modern browsers; Verify)
await indexedDB.databases();
6. Sources for this document
https://developer.chrome.com/docs/devtools/storage/indexeddb
https://developer.chrome.com/docs/devtools/memory-problems/
https://developer.chrome.com/docs/devtools/memory.md.txt
https://developer.mozilla.org/en-US/Web/API/Web_Workers_API/Using_web_workers
https://developer.mozilla.org/en-US/docs/DOM/Using_web_workers
https://www.w3.org/TR/IndexedDB/
https://www.w3.org/TR/2024/WD-wasm-web-api-2-20241206/
https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
https://web.dev/articles/storage-for-the-web
https://docs.opencv.org/5.0/js_tutorials/js_setup/js_usage/js_usage.html
