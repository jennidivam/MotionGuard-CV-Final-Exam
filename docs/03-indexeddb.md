03 · OpenCV.js, WebAssembly, Web Workers, and cv.Mat Memory

Status: research only, code not run · Labels: Sourced / Design choice / Verify

1. What WebAssembly is and why OpenCV.js needs it

Sourced.

WebAssembly (Wasm) is a binary instruction format for a stack-based virtual machine, designed as a portable compilation target and to run at near-native speed. It describes a memory-safe, sandboxed execution environment. Source: webassembly.org.
MDN's concepts page adds that Wasm cannot directly access the DOM; it can only call JavaScript. A compiled Module is stateless and, like a Blob, can be shared between windows and workers via postMessage(). Wasm code enforces the browser's same-origin and permissions policies like other web code. Emscripten is the usual toolchain for compiling C/C++ to Wasm. Source: MDN: WebAssembly concepts.
OpenCV.js is OpenCV's C++ code compiled with Emscripten, plus JavaScript bindings. (Your course slide 6 shows the same chain: OpenCV C/C++ → Emscripten → Wasm + JS bindings → browser.)

What this means for MotionGuard: the heavy pixel math runs in Wasm inside the browser sandbox. JavaScript handles the UI, camera, and storage. No server is involved.

2. How OpenCV.js loads

Sourced. The OpenCV.js usage tutorial describes:

Getting opencv.js from the release docs bundle or from a prebuilt URL of the form https://docs.opencv.org/{VERSION_NUMBER}/opencv.js, or building your own.
Synchronous loading: <script src="opencv.js"></script>.
Asynchronous loading: <script async src="opencv.js" onload="onOpenCvReady();">.
Once ready, you use the global cv object. In the newer (5.x) docs, cv may be a Promise that you must await: cv = (cv instanceof Promise) ? await cv : cv;.
The runtime-ready hook is Emscripten's Module.onRuntimeInitialized.

Sources: Using OpenCV.js (5.0), Using OpenCV.js (3.4.0).

Design choice:

Self-host opencv.js in your repo (for example /vendor/opencv-4.13.0/opencv.js) rather than pointing at docs.opencv.org. Self-hosting means your app makes no third-party requests, which supports the privacy claim (see 07). It also allows your Netlify caching rules to apply (see 05).
Write a loader that handles both patterns (Promise-style cv and onRuntimeInitialized), because the pattern depends on the build:
js
// ILLUSTRATIVE, UNTESTED. Inside the worker, after importScripts('opencv.js')
async function whenCvReady() {
  if (typeof cv === 'undefined') throw new Error('opencv.js did not define cv');
  if (cv instanceof Promise) { cv = await cv; return; }       // 5.x style
  if (cv.Mat) return;                                          // already initialized
  await new Promise((resolve, reject) => {                     // classic style
    const t = setTimeout(() => reject(new Error('cv init timeout')), 30000);
    cv.onRuntimeInitialized = () => { clearTimeout(t); resolve(); };
  });
}

Verify:

Which pattern your downloaded 4.13.0 file uses.
Whether the Wasm binary is embedded in opencv.js (typical of the prebuilt single-file download, which is why the file is large) or loaded from a separate .wasm file. I did not verify either for 4.13.0. Check the downloaded file size and the Network tab. This matters for MIME types in 05.
3. If a .wasm file is fetched separately: MIME type

Sourced. The W3C WebAssembly Web API spec says WebAssembly.instantiateStreaming() and compileStreaming() reject with a TypeError if the response is not CORS-same-origin, does not have an OK status, or does not have the application/wasm MIME type. Extra parameters (even application/wasm;) are not allowed. Source: W3C WebAssembly Web API (also available as a later draft at https://www.w3.org/TR/wasm-web-api-2/).

Many loaders fall back to a non-streaming path when the streaming call fails, but do not rely on that. Serve .wasm as application/wasm.

4. Why use a Web Worker

Sourced. Web Workers run scripts in a background thread so the UI thread is not blocked. Workers have no DOM access. They communicate by postMessage() / onmessage, and data is copied (structured clone) unless transferred. Workers can use importScripts() to load scripts synchronously. If a script fails to load, a NETWORK_ERROR is thrown and subsequent code does not run. The main thread can kill a worker immediately with worker.terminate(). Errors inside a worker surface through the worker's onerror. Sources: MDN: Using Web Workers, MDN: terminate (legacy page).

Why it matters here (Design choice): cv.findContours, blur, and the others over many frames per second can freeze the page if run on the main thread. The worker keeps buttons, the preview, and the camera responsive.

Message flow
Main thread                              Worker
-----------                              ------
new Worker('worker.js')  ──────────────► importScripts('opencv.js'); await cv
                         ◄────────────── {type:'ready'}
getImageData(frame)
postMessage({type:'frame', buf, w, h},
            [buf])       ──────────────► process → boxes + stats
                         ◄────────────── {type:'result', boxes, ratio, id}
(only then send the next frame)
on Stop: postMessage({type:'dispose'}) ► delete prev/kernel Mats
         then worker.terminate() if needed
Transferring frame data

Sourced. MDN's Transferable objects page says an ArrayBuffer can be transferred (moved, zero-copy) rather than copied. Afterwards the sender's buffer is detached and unusable (its byteLength becomes 0). Typed arrays are serializable but not transferable themselves; you transfer their underlying .buffer. ImageBitmap and OffscreenCanvas are also transferable. Source: MDN: Transferable objects.

js
// ILLUSTRATIVE, UNTESTED. Main thread
const img = ctx.getImageData(0, 0, w, h);           // new buffer every frame
worker.postMessage({ type: 'frame', id, w, h, buf: img.data.buffer }, [img.data.buffer]);
// img.data is now detached. Do not touch it again; grab a fresh frame next time.
js
// ILLUSTRATIVE, UNTESTED. Worker side
onmessage = (e) => {
  if (e.data.type === 'frame') {
    const { w, h, buf, id } = e.data;
    const imageData = new ImageData(new Uint8ClampedArray(buf), w, h);
    const result = processFrame(imageData, state, params);   // see doc 01
    postMessage({ type: 'result', id, ...result });
  }
};

Verify: that ImageData can be constructed inside a worker in your target browsers (it is commonly available). If not, cv.matFromArray(h, w, cv.CV_8UC4, uint8Array) is a documented alternative for building a Mat from a JS array; the matFromArray signature appears in the OpenCV.js basic-ops page. Source: Basic Ops.

Backpressure (Design choice)

If the main thread sends frames faster than the worker finishes them, messages queue and latency and memory grow. Keep a boolean inFlight. Send a frame only when it is false, set it true on send, and set it false when a result arrives. Drop frames otherwise.

Detecting a stuck worker (Design choice)

Workers can hang (an infinite loop, a failed importScripts, or an OpenCV exception).

Start a watchdog timer when you send init and expect ready within, say, 30 s. Start another per frame, expecting result within, say, 2–3 s.
On timeout: show a message, call worker.terminate() (MDN: kills the thread immediately), create a fresh Worker, and re-initialize.
Listen to worker.onerror and worker.onmessageerror and surface the message in the UI.
Terminating a worker discards its Wasm heap along with any leaked Mats, which makes it a useful (if blunt) memory-recovery tool.
5. Why every cv.Mat must be deleted

Sourced.

The OpenCV.js tutorial says you must call delete on a cv.Mat to free memory allocated in Emscripten's heap, and links to Emscripten's memory-management notes.
The basic-ops tutorial repeats: "don't forget to delete" Mats, MatVectors, and the Mat you get from matVec.get(i).

Sources: Using OpenCV.js, Basic Ops.

Explanation (Design / general knowledge, consistent with the sources): a cv.Mat in JavaScript is a small wrapper object around a block of memory inside the WebAssembly heap. JavaScript's garbage collector only sees and frees the wrapper; it does not know about, and will not free, the pixel data in the Wasm heap. If you create several Mats per frame at 10 fps and never call .delete(), the Wasm heap grows every second until the tab slows down or crashes.

Rules that prevent leaks
Every new cv.Mat(), cv.matFromImageData(...), clone(), new cv.MatVector(), and matVector.get(i) gets a matching .delete().
Put per-frame cleanup in a finally block so an exception cannot skip it (see the sketch in 01).
Keep long-lived Mats (the previous frame, the kernel) in one clearly named object. Delete and replace the previous-frame Mat each cycle. Delete everything on Stop/dispose.
matVector.get(i) returns a new Mat wrapper each time. Delete it inside the loop.
Do not delete a Mat twice (that throws) and do not use one after deleting.
A debug counter (Design choice)
js
// ILLUSTRATIVE, UNTESTED. Wrap allocation to count live Mats during development
const live = new Set();
function track(m) { live.add(m); return m; }
function free(m)  { if (m && live.delete(m)) m.delete(); }
// After each frame in dev mode: postMessage({type:'dbg', liveMats: live.size});
// liveMats should return to a small constant (the long-lived Mats), not climb.

Use this together with the DevTools techniques in 06.

6. Offline reopening (course connection)

Your course slides (slide 9) describe a service worker plus Cache API storing the HTML, JS, and Wasm assets so the app can reopen offline. This is not in your assigned resource list, so I have not researched it here. If your guide or rubric requires offline support, ask me and I will research service workers and the Cache API with sources. Note that a service worker is another script and cache layer that can cause stale-asset confusion during debugging.

7. Sources for this document
https://webassembly.org/
https://developer.mozilla.org/docs/WebAssembly/Concepts
https://www.w3.org/TR/2024/WD-wasm-web-api-2-20241206/
https://docs.opencv.org/5.0/js_tutorials/js_setup/js_usage/js_usage.html
https://docs.opencv.org/3.4.0/d0/d84/tutorial_js_usage.html
https://docs.opencv.org/4.x/de/d06/tutorial_js_basic_ops.html
https://developer.mozilla.org/en-US/Web/API/Web_Workers_API/Using_web_workers
https://developer.mozilla.org/en-US/docs/DOM/Using_web_workers
https://developer.mozilla.org/docs/Web/API/Web_Workers_API/Transferable_objects
