05 · Deploying MotionGuard as a Static Site on Netlify

Status: research only, nothing deployed or tested · Labels: Sourced / Design choice / Verify

1. Suggested repository layout (Design choice)

No build step, no backend, no functions. The publish directory is the repo root (or a public/ folder).

motionguard/
├─ index.html
├─ css/app.css
├─ js/
│  ├─ main.js            # UI, camera, worker wiring, IndexedDB calls
│  ├─ db.js              # IndexedDB helpers
│  └─ worker.js          # loads OpenCV.js and runs the pipeline
├─ vendor/
│  └─ opencv-4.13.0/
│     └─ opencv.js       # self-hosted copy (plus .wasm if your build has one)
├─ _headers              # Netlify headers (MIME, caching, security)
└─ README.md

Because you are using Claude Free and uploading manually, you can either upload the folder through Netlify's web UI or push it to GitHub and connect Netlify. I did not retrieve Netlify's drag-and-drop deploy documentation this session, so check Netlify's current docs for the exact UI steps. A third-party Netlify setup guide I retrieved describes the Git route: create a Netlify account, choose to import from Git, connect GitHub, pick the repository, accept default settings, and deploy; later pushes to main redeploy automatically. That guide is for a different project, so use it only as a general pattern. Source: DevsCard setup guide (Netlify via Git)

Size caution (Verify): the OpenCV.js prebuilt file is large (often several MB; check yours). Check any file-size or upload limits that apply to your Netlify plan and upload method.

Get opencv.js (Verify): the OpenCV.js tutorial documents the URL pattern https://docs.opencv.org/{VERSION_NUMBER}/opencv.js and says you can also build your own or use the file from the release docs zip. I could not download anything in my environment (no network from the sandbox), so I have not confirmed that a 4.13.0 file exists at that path. Download it in your browser, confirm it loads, and commit it to your repo. Source: Using OpenCV.js

2. Custom headers on Netlify (Sourced)
You can set custom headers with a plain-text _headers file saved in the publish directory, or with [[headers]] blocks in netlify.toml.
In _headers, a URL path goes on its own line, with its headers indented below it. Wildcards and placeholders are supported in paths.
You can set most HTTP response headers this way. Netlify's docs list some it ignores because its servers must control them, such as Accept-Ranges, Age, Allow, Alt-Svc, Connection, Content-Encoding, Content-Length, Content-Range, Date, Location, Server, Set-Cookie (may be overridden), Trailer, Transfer-Encoding, and Upgrade. Content-Type is not on the list I retrieved, so you can set it.
Custom headers apply only to files Netlify serves from its own store, not to proxied content or function responses.
Multiple headers of the same name are combined into one value.

Source: Netlify docs: Custom headers

3. MIME types for OpenCV.js and WASM
File	Correct Content-Type	Notes
opencv.js, worker.js	text/javascript (also accepted: application/javascript)	Static hosts normally get this right
*.wasm (if separate)	application/wasm	Sourced: streaming instantiate requires exactly this type (W3C Web API)

I did not retrieve a Netlify page stating what Netlify serves for .wasm by default. Do not assume. Verify after deploy, and set it explicitly in _headers as a safeguard:

# _headers  (ILLUSTRATIVE, UNTESTED)
/vendor/*.wasm
  Content-Type: application/wasm

How to verify after deploying (replace the URL):

bash
curl -sI https://YOUR-SITE.netlify.app/vendor/opencv-4.13.0/opencv.js | grep -i -E "^(HTTP|content-type|cache-control|content-length)"

Or open DevTools → Network, click the file, and read Response Headers. If your OpenCV.js build embeds the Wasm (no separate .wasm request appears), the .wasm rule is harmless but unused.

4. Caching
Netlify defaults (Sourced)
Netlify's caching overview says static asset responses are cached on Netlify's edge and automatically invalidated whenever a deploy changes content. Static assets can only change with new deploys, and Netlify's CDN treats them as fresh until the next deploy or a manual purge. Dynamic responses (functions, edge functions, proxies) are not cached by default.
A web.dev article describes Netlify's default as the "no caching at all" browser behavior: the browser must revalidate on every load (Cache-Control: max-age=0, must-revalidate-style), which costs a small round trip but avoids stale files.

Sources: Netlify docs: Caching overview, web.dev: Love your cache.

What this means for you (Design choice)
Your own files (index.html, main.js, worker.js, CSS) change as you develop. Keep Netlify's default (revalidate every time). Do not give them long cache lifetimes, or you will keep seeing old code after a redeploy and confuse your debugging.
OpenCV.js is large and never changes for a given version. Giving it a long browser cache avoids re-downloading several MB on every visit. The safe way to do this is to put the version in the path (/vendor/opencv-4.13.0/…) and mark only that path immutable. If you ever swap the file, change the folder name.
# _headers  (ILLUSTRATIVE, UNTESTED)
/vendor/opencv-4.13.0/*
  Cache-Control: public, max-age=31536000, immutable

The web.dev article recommends long, immutable caching for fingerprinted or versioned URLs and revalidation for friendly URLs. Source: web.dev: Love your cache

Stale-file troubleshooting

If you see old behavior after a deploy: hard reload, check DevTools → Network → Disable cache, and check Application → Service Workers (a service worker, if you add one for offline support, can serve old files).

5. Suggested security and privacy headers (Design choice, Verify before relying)
# _headers  (ILLUSTRATIVE, UNTESTED)
/*
  Permissions-Policy: camera=(self), microphone=(), geolocation=()
  Referrer-Policy: no-referrer
  X-Content-Type-Options: nosniff
  Content-Security-Policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; worker-src 'self'; img-src 'self' blob: data:; media-src 'self' blob:; style-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'
Sourced: Permissions-Policy: camera=(self) is the form shown on MDN's getUserMedia page. See MDN getUserMedia.
Not sourced / Verify: the exact CSP above (especially 'wasm-unsafe-eval', and whether your OpenCV.js build needs 'unsafe-eval' or blob: workers) is from my general knowledge. I did not fetch MDN's CSP pages. A Wikipedia overview I retrieved only notes that browsers treat Wasm differently under CSP and that Chrome historically required unsafe-eval, which is a reason to test rather than assume. Test procedure: deploy with the CSP in report-only form first (Content-Security-Policy-Report-Only), open the console, run Start/Stop and a detection, and fix any violation messages before enforcing.
Why this matters for the assignment: a strict CSP with connect-src 'self' means the page cannot send data to another origin, even if a bug or injected script tried. That is a concrete, checkable technical enforcement of "no transmission of webcam frames". It does not stop the hosting provider from seeing normal request logs for your files.
6. Redirects and SPA routing

A single-page index.html app does not need _redirects. Skip it unless you add multiple routes.

7. Post-deploy verification checklist (you run these)
[ ] Site loads over https:// (required for the camera; see 02).
[ ] DevTools Network at load: every request goes to your own Netlify domain. No third-party hosts (fonts, CDNs, analytics).
[ ] opencv.js returns 200 with a JavaScript content type; .wasm (if any) returns application/wasm.
[ ] After Start, the Network tab shows no new requests while detecting.
[ ] Reload: opencv.js is served from cache (shows "(disk cache)" or 304) if you set long caching.
[ ] No red CSP violations in the Console.
[ ] Redeploy a small change to main.js; confirm the change appears after a normal reload.
[ ] Test on a second device or browser.
8. Sources for this document
https://docs.netlify.com/manage/routing/headers/
https://docs.netlify.com/build/caching/caching-overview
https://web.dev/articles/love-your-cache
https://www.w3.org/TR/2024/WD-wasm-web-api-2-20241206/
https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia
https://docs.opencv.org/5.0/js_tutorials/js_setup/js_usage/js_usage.html
https://devscard.gitbook.io/docs/setup-guide (general Git-to-Netlify pattern only)
