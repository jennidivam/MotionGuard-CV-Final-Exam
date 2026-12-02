07 · Privacy and Responsible Design for MotionGuard

Status: research and design guidance · Labels: Sourced / Design choice / Verify

This document is engineering and ethics guidance for a class project. It is not legal advice. Laws on recording people, and on storing images of them, vary by country and state.

1. What "privacy-first" can honestly mean here

MotionGuard's claim is: webcam frames are processed on your device, in the browser, and are never transmitted. That is a narrow, checkable claim. It is not the same as "nothing can ever go wrong." State it precisely and show how to verify it.

What the platform gives you (Sourced)
Browsers must get the user's permission before opening a camera, and must show an indicator while a device is in use. The getUserMedia call only works in secure contexts. Source: MDN getUserMedia.
WebAssembly runs in a memory-safe, sandboxed environment, and Wasm code obeys the browser's same-origin and permissions policies. Sources: webassembly.org, MDN WebAssembly concepts.
IndexedDB follows the same-origin policy: other sites cannot read your stored data. Source: MDN IndexedDB.
Stopping every track on the stream tells the browser the camera is no longer needed, so the browser can release the device. Source: MDN MediaStreamTrack.stop().
What you must do yourself (Design choice)
Principle	Concrete implementation
Consent before capture	Camera starts only after the user clicks Start; no prompt at page load (02)
No network use for frames	No fetch, XMLHttpRequest, WebSocket, sendBeacon, or image URLs that carry frame data; no analytics, fonts, or CDN scripts at all
Technical enforcement, not just a promise	CSP with connect-src 'self' and no third-party origins (05); Permissions-Policy: camera=(self)
Visible status	An in-app "Camera ON" banner and a clear Stop button, in addition to the browser's indicator
Data minimization	Store event metadata (time, duration, motion amount, box size) by default. Snapshots are optional and off by default
Short retention	Auto-prune: keep the most recent N events (and snapshots), and let the user choose N
User control	One-click Delete all data, per-event delete, and Export
Release the camera	Stop tracks on Stop, on pagehide, and when the track ends (02)
No raw video recording	Never store or upload video, and do not keep frames in memory longer than one processing cycle
Honest labeling	Say what the tool is and is not (see section 4)
2. How to prove the "no transmission" claim (Design choice)

Put this in your write-up and demo it live:

Open DevTools → Network, clear the log, and note that after the initial page load only your own Netlify domain appears.
Click Start and generate motion. Show that no new requests appear (filter by "All", watch the request counter).
Show the response headers on the document: the CSP and Permissions-Policy.
Show the source: grep your repository for fetch(, XMLHttpRequest, WebSocket, sendBeacon, http://, and https:// and explain every hit (there should be none that send data).
Optional: switch the browser to Offline in DevTools Network and show that detection and logging still work, which would mean nothing depends on a server. (This requires your assets to be cached or already loaded; see the offline note in 03.)

Be precise about what this shows. It shows the app sends no frames. Netlify, as the host, still serves your static files and, like any web host, may record normal request metadata (such as the IP address of whoever loads the page). I did not retrieve Netlify's logging policy, so do not claim anything stronger than "no webcam frames or detection data are sent to any server." Verify the host's privacy terms if you want to say more.

3. Risks that remain even with local-only processing (Design choice)
Risk	Why it matters	Mitigation
Data at rest is not encrypted by the app	IndexedDB contents (especially snapshots) can be read by anyone with access to the user's browser profile, or by malware or an extension	Keep snapshots optional; short retention; tell the user; consider not saving images at all
Shared computers	The next person using the same browser profile can open the log	Delete-all button; mention private windows
Cross-site scripting (XSS)	An injected script could read the log or the camera stream	Strict CSP; no innerHTML with user data; no third-party scripts
Eviction and loss	Best-effort storage can be cleared by the browser (MDN)	Tell the user the log is not a guaranteed record; offer Export
Browser camera bugs	Rare cases of a camera light staying on after stop exist in bug trackers (example)	Test your target browsers; tell users to check the camera light
Third-party library supply chain	A compromised script could exfiltrate data	Self-host a pinned opencv.js; keep the CSP strict
4. Responsible use and limits

Who might be on camera. A webcam sees more than the owner: family members, roommates, visitors, neighbors through a window.

Design the UI and README to say the user is responsible for pointing the camera only at spaces and people they have the right to record. Do not frame the project as covert monitoring.
Do not add features that hide the camera indicator, run silently in the background, or start without an explicit click.
Consider recommending that users tell other people in the space that motion detection is active.
Laws on recording, particularly audio, and on storing images of people differ widely. MotionGuard does not use audio, which avoids one common legal issue. Verify local rules before deploying beyond a class demo. This is not legal advice.

What the algorithm can and cannot do.

It detects pixel change, not people. Pets, shadows, curtains, flicker, and camera auto-exposure shifts all cause "motion." Say so, and show your false-positive handling (01).
It can miss slow movement, motionless people, or movement outside the frame. Do not present it as a security system, an alarm, a safety device, or evidence collection.
It does no face recognition and no identification. Say that explicitly, and keep it that way. Adding recognition changes the ethical and legal picture substantially.
Lighting and camera quality affect results. Document the conditions you tested.

Transparency. In the UI and README, state: what is processed (video frames, in memory, on this device), what is saved (event times and sizes; images only if enabled), where it is saved (this browser's IndexedDB on this device), how long, and how to delete it.

Accessibility and fairness. Provide keyboard-operable Start/Stop, visible focus states, clear text status (not color alone), and sensible contrast. Motion detection itself is not demographically biased in the way face recognition can be, but it is sensitive to lighting, so test in more than one lighting condition.

Honest documentation of your own testing. In your write-up, separate what you tested (browsers, devices, lighting, durations) from what you assumed. This document does the same for the research.

5. A short privacy notice you can adapt (Design choice)

MotionGuard keeps your camera on your device. The camera turns on only when you press Start and turns off when you press Stop. Video frames are analyzed in your browser and are never uploaded or sent anywhere. By default MotionGuard saves only the time and size of detected motion in this browser. Snapshots are saved only if you turn that option on. You can export or delete everything at any time. Clearing your browser data also removes it. MotionGuard detects movement, not people, and is not a security or safety system.

6. Sources for this document
https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia
https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/stop
https://developer.mozilla.org/docs/WebAssembly/Concepts
https://webassembly.org/
https://developer.mozilla.org/docs/IndexedDB
https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
https://bugzilla.mozilla.org/show_bug.cgi?id=2007284
