02 · Webcam Access with getUserMedia: Start, Permission, Stop

Status: research only, code not run · Labels: Sourced / Design choice / Verify

1. What getUserMedia does (Sourced)
navigator.mediaDevices.getUserMedia(constraints) prompts the user for permission to use a camera or microphone and returns a Promise for a MediaStream.
It rejects with NotAllowedError if permission is denied (and in other cases where the device cannot be used) and with NotFoundError if no matching device exists.
It is only available in secure contexts. On an insecure page, navigator.mediaDevices is undefined, and calling it throws a TypeError. MDN describes a secure context as HTTPS, localhost, or a file: URL. Netlify serves HTTPS, so a deployed site qualifies.
The Promise may never settle if the user ignores the prompt. MDN notes the user is not required to make a choice.
Browsers must ask permission at least the first time and must show an on-screen indicator that the camera is in use.

Sources:

MDN: MediaDevices.getUserMedia()
MDN: MediaStreamConstraints (secure-context wording)

Other error types listed on MDN, useful for user-facing messages:

Error	Typical meaning
NotAllowedError	User denied, the browser or OS blocked it, or a Permissions Policy forbids it
NotFoundError	No camera matching the constraints
NotReadableError	Permission granted but the hardware or OS could not open the camera (another app may hold it)
OverconstrainedError	Your constraints cannot be satisfied
AbortError	Some other problem prevented use of the device
TypeError	Empty constraints, or insecure context

Source: MDN getUserMedia.

2. Request permission only after the user clicks Start

Requirement: no camera prompt on page load. Do not call getUserMedia at load time or on any timer. Call it only inside the click handler of the Start button.

Design choice:

Page load shows a plain explanation ("MotionGuard uses your camera only after you press Start. Frames never leave this device.") and a Start button.
Disable Start immediately on click to prevent double requests.
Show a "Waiting for permission…" state. Because the Promise can hang, give the user a Cancel path.
Handle the race where the user clicks Stop while the permission Promise is still pending. When the Promise later resolves, check a wantRunning flag and stop the new stream's tracks immediately if the user already cancelled. Otherwise the camera could turn on after the user said stop.
js
// ILLUSTRATIVE, UNTESTED
let stream = null;
let wantRunning = false;

startBtn.addEventListener('click', async () => {
  wantRunning = true;
  setState('requesting');
  try {
    const s = await navigator.mediaDevices.getUserMedia({
      video: { width: { ideal: 640 }, height: { ideal: 480 }, facingMode: 'user' },
      audio: false                       // never request the microphone
    });
    if (!wantRunning) {                  // user pressed Stop/Cancel meanwhile
      s.getTracks().forEach(t => t.stop());
      return;
    }
    stream = s;
    video.srcObject = stream;
    await video.play();
    stream.getVideoTracks()[0].addEventListener('ended', onTrackEnded);
    setState('running');
    startFrameLoop();
  } catch (err) {
    wantRunning = false;
    setState('idle');
    showCameraError(err);                // map err.name to a friendly message
  }
});

Notes:

audio: false makes the privacy story simpler: the app never touches the microphone. Per MDN, false for a type means that track type must not be present.
Constraint values like ideal: 640 are Design choice. Lower resolution means less processing.
Verify how video.play() behaves in your target browsers. Setting muted and playsInline on the <video> element is commonly needed on mobile. I did not retrieve a source for that.
3. Release camera tracks on Stop (Sourced + Design)

Sourced. MDN says MediaStreamTrack.stop() tells the user agent that the track's source is no longer needed. The track becomes ended immediately and no ended event fires for that call. If several tracks use the same source, the source itself stops only once no track is using it. MDN's example stops every track, then sets srcObject = null to sever the link to the stream so it can be released. Source: MDN: MediaStreamTrack.stop()

js
// ILLUSTRATIVE, UNTESTED
function stopCamera() {
  wantRunning = false;
  stopFrameLoop();                                  // cancel timers/rAF first
  if (stream) {
    stream.getTracks().forEach(t => t.stop());      // release the camera
    stream = null;
  }
  video.pause();
  video.srcObject = null;                           // drop the reference
  setState('idle');
}

stopBtn.addEventListener('click', stopCamera);
window.addEventListener('pagehide', stopCamera);    // belt and braces

Design choice:

Stop the frame loop before stopping tracks so no half-finished frame touches a dead video.
Also call stopCamera() on pagehide and when the tab becomes hidden if you choose to pause in the background.
Listen for the track ended event. It can fire if the camera is unplugged or the user revokes permission, so the UI should fall back to "idle" rather than showing a frozen frame as "running".
Do not hold a stopped MediaStream in a long-lived variable.

Edge case, Verify (Sourced as a bug report only): a closed Mozilla bug report describes a macOS Firefox case where, after all tracks were stopped (readyState was "ended"), the OS camera light stayed on. The reporter said the permission dialog had been accepted before its preview finished loading, and the status was later closed. This is a browser bug, not something app code can fix, but it shows why your test plan should include "does the camera light go out after Stop?" on every browser you demo. Source: Mozilla Bug 2007284

4. Frame loop

Design choice:

Use a hidden <video> as the source and a small offscreen or hidden <canvas> for downscaled frames.
Throttle to roughly 5–10 fps with setTimeout or a timestamp check inside requestAnimationFrame. Motion detection does not need 60 fps.
Use a single "in-flight" flag: do not send a new frame to the worker until the previous result has returned (see 03).
Draw the live preview and bounding boxes on a separate visible canvas so detection and display are decoupled.
5. Permissions Policy and iframes (Sourced)

MDN documents that the camera Permissions Policy directive controls access, with an example header Permissions-Policy: camera=(self). An embedded iframe needs allow="camera". For a standalone static page you do not need an iframe. Setting camera=(self) in your Netlify _headers file is a reasonable hardening step (see 05). Source: MDN getUserMedia: Security / Permissions Policy

6. Test checklist (you run these)
[ ] Fresh page load: no camera prompt, no camera indicator.
[ ] Click Start, then Block: friendly message, app returns to idle.
[ ] Click Start, then Allow: preview appears, indicator is on.
[ ] Click Stop: indicator goes off, stream.getTracks().every(t => t.readyState === 'ended') before nulling.
[ ] Click Start, then Stop before answering the prompt: camera does not turn on afterwards.
[ ] Start, Stop, Start again: works, no duplicated loops or duplicated event listeners.
[ ] Close or reload the tab while running: indicator goes off.
[ ] DevTools Network tab: no request carries any frame data.
7. Sources for this document
https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia
https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamConstraints
https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/stop
https://bugzilla.mozilla.org/show_bug.cgi?id=2007284
