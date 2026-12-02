MotionGuard Research Pack

Project: MotionGuard, a privacy-first, browser-based webcam motion detector with a local activity log
Course: CAI 2840 Introduction to Computer Vision, final exam
Constraints: runs entirely in the browser; static site on Netlify; no backend, cloud processing, API keys, or transmission of webcam frames

This is a research pack, not an application. It explains how the pieces work, links to official sources, and gives untested sketches for you to adapt and test.

Index
File	Covers	Your question #
01-motion-detection-pipeline.md	Frame differencing, grayscale, Gaussian blur, threshold, morphology, contours, bounding boxes, OpenCV.js functions, parameters, false positives	1
02-webcam-getusermedia-lifecycle.md	getUserMedia, permission only after Start, releasing tracks on Stop, error types, race conditions	2
03-opencvjs-wasm-worker-memory.md	WebAssembly basics, OpenCV.js loading, Web Worker design, transferables, stuck-worker handling, why every cv.Mat must be deleted	3
04-indexeddb-storage.md	Schema for events, timestamps, snapshot Blobs, settings; versioning; transactions; persistence after refresh; quotas	4
05-netlify-deployment.md	Static deploy, _headers, MIME types, caching, CSP and Permissions-Policy, post-deploy checks	5
06-devtools-troubleshooting.md	Loading failures, stuck worker, IndexedDB errors, memory leaks, with Chrome DevTools	6
07-privacy-responsible-design.md	What "privacy-first" can honestly claim, how to prove it, remaining risks, responsible use	7
How to read the labels

Each document marks its statements:

Sourced: stated in a page I retrieved this session. A link follows.
Design choice: my engineering recommendation. Not from a source.
Verify: something to confirm in your own browser or in the docs before relying on it or citing it.

Many code blocks are headed ILLUSTRATIVE, UNTESTED. That label is literal.

Honest status: what was and was not done

Done

Searched and read official documentation for OpenCV.js (usage, basic ops, smoothing, morphology, contours), MDN (getUserMedia, MediaStreamTrack.stop, Web Workers, transferable objects, IndexedDB, Storage API and quotas), W3C (IndexedDB 3.0, WebAssembly Web API), webassembly.org, Chrome DevTools (IndexedDB, memory), Netlify (custom headers, caching), and web.dev.
Looked at your course masterclass slides (see "Course alignment" below).

Not done

No code was run or tested. My sandbox has no network access, and I did not execute any of the sketches. Nothing here has been verified in a browser. Please test everything yourself.
No deployment was made and I cannot access your GitHub or Netlify.
Your assigned OpenCV.js 4.13.0 tutorial root page could not be fetched (the site returned a bot-detection block). I used the same tutorials from other documentation versions (3.4.x, 4.x, 5.0). Function signatures I cite are stable across these, but confirm against the 4.13.0 pages in your browser before citing a version number.
The "Guide for final project" link (https://cvfinal-doc-scanner.netlify.app/guide/) could not be opened. It was not retrievable through my tools; the project file contains only that URL. Search results for it returned unrelated document-scanner pages, which I ignored. If the guide contains a rubric or required deliverables, please paste its text and I will map this research to it.
I did not verify that opencv.js for 4.13.0 exists at the docs.opencv.org/4.13.0/opencv.js URL pattern, whether it embeds its Wasm, or exactly which functions it exposes. Doc 01 gives a console check, and doc 03 and doc 05 say what to look for.
Not researched (out of your list): service workers and the Cache API for offline use, which your slides mention.
Course alignment (from your masterclass slides)

The PDF you added has 10 slides, all images with no text layer, so I read them visually. Points that matter for MotionGuard:

Three pillars: WebAssembly (compiled runtime), IndexedDB (structured storage), OpenCV.js (vision operations). The research pack maps directly onto these.
"Delete every allocated Mat" appears as an explicit warning (slide 7). Doc 03 covers it in depth.
"Measure the pipeline, not the slogan" (slide 5). Consider logging per-frame processing time (ms) and showing it in the UI; a small benchmark table makes a strong write-up.
"Refresh survives ≠ permanent backup" and "export it" (slides 8 and 10). Doc 04 recommends Export and persist().
Offline reopening via a service worker and Cache API (slide 9), and a mission to save, reload, and test offline (slide 10). If this is graded, ask me to research it.
Slides use cv.Canny for edges; MotionGuard uses differencing, thresholding, and contours instead. Say why in your write-up (Canny finds edges in one image; MotionGuard needs change between images).

I did not see the exam rubric. Treat this alignment as an observation from the slides, not as the grading criteria.

Suggested order of work
Download opencv.js (4.13.0 if available) and run the console function check in doc 01.
Build the camera Start/Stop flow and test it (doc 02 checklist).
Build the worker with ready, per-frame in-flight control, and a watchdog (doc 03).
Add the pipeline and tune parameters on your own camera (doc 01).
Add IndexedDB for settings first, then events, then optional snapshots (doc 04).
Deploy to Netlify with _headers (doc 05); run the post-deploy checklist.
Run the leak test and the "no network after load" demo (docs 06 and 07).
Write up what you tested, on which browsers and devices, and what you did not.
Master source list

Only pages I actually retrieved this session. Where I used a different documentation version than the one you assigned, it is noted.

OpenCV.js

Using OpenCV.js (5.0): https://docs.opencv.org/5.0/js_tutorials/js_setup/js_usage/js_usage.html
Using OpenCV.js (3.4.0): https://docs.opencv.org/3.4.0/d0/d84/tutorial_js_usage.html
Basic operations (Mat, matFromImageData, delete rules): https://docs.opencv.org/4.x/de/d06/tutorial_js_basic_ops.html
Smoothing (GaussianBlur): https://docs.opencv.org/5.x/dd/d6a/tutorial_js_filtering.html
Morphological transformations (JS, 3.4.20): https://docs.opencv.org/3.4.20/d4/d76/tutorial_js_morphological_ops.html
Morphological transformations (concepts): https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html
Contours getting started (JS): https://docs.opencv.org/5.0/js_tutorials/js_imgproc/js_contours/js_contours_begin/js_contours_begin.html
Bounding rects and circles: https://docs.opencv.org/5.x/da/d0c/tutorial_bounding_rects_circles.html
Camera example source (mirror): https://sources.debian.org/src/opencv/4.5.1%2Bdfsg-5/doc/js_tutorials/js_assets/js_imgproc_camera.html
Assigned entry page (could not fetch): https://docs.opencv.org/4.13.0/d5/d10/tutorial_js_root.html

WebAssembly

https://webassembly.org/
MDN concepts: https://developer.mozilla.org/docs/WebAssembly/Concepts
W3C WebAssembly Web API: https://www.w3.org/TR/2024/WD-wasm-web-api-2-20241206/

Camera

https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia
https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamConstraints
https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/stop
https://bugzilla.mozilla.org/show_bug.cgi?id=2007284

Web Workers

https://developer.mozilla.org/en-US/Web/API/Web_Workers_API/Using_web_workers
https://developer.mozilla.org/en-US/docs/DOM/Using_web_workers
https://developer.mozilla.org/docs/Web/API/Web_Workers_API/Transferable_objects

IndexedDB and storage

https://developer.mozilla.org/docs/IndexedDB
https://www.w3.org/TR/IndexedDB/
https://developer.mozilla.org/docs/Web/API/Storage_API
https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
https://web.dev/articles/storage-for-the-web
https://web.dev/articles/persistent-storage

Chrome DevTools

IndexedDB: https://developer.chrome.com/docs/devtools/storage/indexeddb
Memory problems: https://developer.chrome.com/docs/devtools/memory-problems/
Memory panel: https://developer.chrome.com/docs/devtools/memory.md.txt

Netlify and caching

Custom headers: https://docs.netlify.com/manage/routing/headers/
Caching overview: https://docs.netlify.com/build/caching/caching-overview
web.dev caching: https://web.dev/articles/love-your-cache
General Git-to-Netlify pattern (different project): https://devscard.gitbook.io/docs/setup-guide
Before you cite anything

For a graded write-up, open each link yourself and confirm the claim, especially for items labeled Verify. I summarized the pages in my own words and may have missed details or version differences.
