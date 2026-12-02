01 · Motion Detection Pipeline (Frame Differencing → Bounding Boxes)

Project: MotionGuard · Course: CAI 2840 · Status: research only, code not run

Labels used in this document:

Sourced: stated in a page I retrieved this session (link given).
Design choice: my recommendation or engineering judgment. Not from a source.
Verify: something you should confirm in your own browser before relying on it.
1. The idea in one paragraph

Motion detection by frame differencing compares the current video frame to a reference (usually the previous frame, or a slowly updating background). Pixels that changed by more than a threshold are marked white on a black mask. Small specks are cleaned up with morphology, connected white regions are found as contours, tiny regions are discarded, and each remaining region gets a bounding box. If enough area is moving, MotionGuard records a motion event.

This is classical computer vision. It uses no machine learning, so it can say "something changed here" but never "that is a person."

2. Pipeline, step by step
#	Step	Why it is there	OpenCV.js function(s)
1	Grab a frame from <video> into a canvas, read pixels	OpenCV works on pixel arrays, not on a video element	ctx.getImageData(...) then cv.matFromImageData(imageData) (or cv.imread(canvas) on the main thread)
2	Convert to grayscale	Motion only needs brightness; one channel is cheaper and less noisy than three	cv.cvtColor(src, dst, cv.COLOR_RGBA2GRAY)
3	Gaussian blur	Camera sensor noise and compression artifacts flicker frame to frame; blurring suppresses them so they do not count as motion	cv.GaussianBlur(src, dst, new cv.Size(k, k), 0, 0, cv.BORDER_DEFAULT)
4	Absolute difference vs. previous (blurred) frame	The size of the per-pixel change	cv.absdiff(prev, curr, diff)
5	Threshold	Turn "how much changed" into a yes/no mask	cv.threshold(diff, mask, T, 255, cv.THRESH_BINARY)
6	Morphology (dilate, or close/open)	Dilate joins fragments of one moving object; opening removes isolated specks; closing fills small holes	cv.getStructuringElement, cv.dilate, cv.erode, cv.morphologyEx
7	Find contours	Group white pixels into regions	cv.findContours(mask, contours, hierarchy, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE)
8	Filter by area	Ignore regions smaller than minArea	cv.contourArea(cnt)
9	Bounding box	Rectangle to draw and to log	cv.boundingRect(cnt)
10	Decide "motion event"	Total moving area or number of boxes above a limit, plus a cooldown so one gesture is not 50 events	your own JavaScript
11	Delete every Mat	See 03	.delete()
3. What the sources confirm

Reading and showing images, and memory. The OpenCV.js "Using OpenCV.js" tutorial shows cv.imread and cv.imshow. It also states that you must call delete on a cv.Mat to free memory allocated in Emscripten's heap. Sources: Using OpenCV.js (5.0 docs), Using OpenCV.js (3.4.0 docs).

Creating Mats from canvas pixels. The OpenCV.js "Basic Operations on Images" tutorial documents cv.matFromImageData(imgData) for a Mat built from ctx.getImageData(...). It also documents mat_clone() for a deep copy, and warns that Mats, MatVectors, and Mats obtained from matVec.get(i) all need deleting. Source: Basic Ops (OpenCV.js).

Gaussian blur. The OpenCV.js smoothing tutorial lists the signature cv.GaussianBlur(src, dst, ksize, sigmaX, sigmaY = 0, borderType = cv.BORDER_DEFAULT). It describes blurring as a low-pass filter that removes noise at the cost of softening edges. Source: Smoothing Images (OpenCV.js).

A working OpenCV.js example (from OpenCV's own documentation sources) calls it as cv.GaussianBlur(src, dst, {width: n, height: n}, 0, 0, cv.BORDER_DEFAULT). The same page also demonstrates grayscale conversion, thresholding, adaptive thresholding, and the morphology operations on live camera video. Sources: js_imgproc_camera.html (Debian mirror of OpenCV 4.5.1 docs source), rendered demo page, 3.4 docs.

Morphology. The OpenCV.js morphology tutorial documents cv.erode, cv.dilate, cv.morphologyEx, and cv.getStructuringElement(shape, ksize, anchor). It says these are normally applied to binary images. Source: Morphological Transformations (OpenCV.js 3.4.20 docs).

The general OpenCV morphology tutorial gives the meaning of each operation:

Opening is erosion followed by dilation, useful for removing noise.
Closing is dilation followed by erosion, useful for closing small holes in foreground objects.
Dilation grows the white object and can join broken parts.

Source: Morphological Transformations (OpenCV 4.x docs).

Contours. The OpenCV.js contours tutorial states the following:

Contours are found on binary images, so apply a threshold (or Canny) first.
The object to find must be white on a black background.
The source image is not modified by findContours since OpenCV 3.2.
cv.CHAIN_APPROX_SIMPLE removes redundant points and compresses the contour to save memory.
The signature is cv.findContours(image, contours, hierarchy, mode, method, offset).

Source: Contours: Getting Started (OpenCV.js).

Bounding rectangles. OpenCV's "Creating bounding boxes and circles for contours" tutorial shows the standard pattern: findContours, optionally approxPolyDP, then boundingRect per contour. That page shows C++, Java, and Python, not JavaScript. Source: Bounding rects tutorial (OpenCV 5.x docs).

Verify: I did not retrieve a JavaScript page documenting cv.boundingRect, cv.absdiff, cv.threshold, or cv.contourArea specifically. They are standard OpenCV functions, but OpenCV.js builds can expose a subset. Run this in the console after OpenCV.js loads and confirm every value is "function":

js
['cvtColor','GaussianBlur','absdiff','threshold','getStructuringElement',
 'dilate','erode','morphologyEx','findContours','contourArea','boundingRect',
 'matFromImageData','accumulateWeighted']
  .map(n => [n, typeof cv[n]]);

If any show "undefined" in the build you chose, either pick a different build or implement that step another way (for example, compute a running average in plain JavaScript).

4. Frame differencing vs. a background model

Design choice (not from a source):

Previous-frame differencing is simplest. It detects change, so a person who stops moving disappears from the mask, and slow movement can be missed.
Running-average background (blend each new frame into a stored background with a small weight, then diff against it) is more stable against slow lighting drift and holds a stationary intruder in the mask longer. cv.accumulateWeighted is the usual tool. Verify it exists in your build (see the check above).
For a final exam project, previous-frame differencing with a good blur and cooldown is a defensible choice. Document the trade-off in your write-up.
5. Starting parameters (heuristics, tune on your own camera)

Design choice. These are common starting points, not sourced values.

Parameter	Starting point	Effect
Frame size for processing	downscale to about 320×240	Much faster; motion detection rarely needs full resolution
Processing rate	5–10 frames/second	Saves CPU and battery; adequate for motion
Blur kernel	15–21 (must be odd)	Larger means fewer false positives but less sensitivity to small motion
Threshold T	20–30 (of 255)	Lower means more sensitive and more noise
Dilate iterations	2	Joins nearby fragments
minArea	about 0.5–1% of the frame	Ignores insects, noise, and small flicker
Cooldown	3–5 seconds	One physical event is one log entry

Expose threshold, minArea, and sensitivity as sliders. Those settings are what you persist in IndexedDB (see 04). Your course slides also end with the mission "change a threshold, save, reload", so a visible threshold control fits the assignment.

6. Common false-positive sources

Design choice / general experience, not sourced:

Camera auto-exposure and auto-white-balance shifting the whole frame's brightness. Add a rule: if more than about 60–70% of the frame changed at once, treat it as a lighting change, not motion.
Screen glow, flickering lights, and curtains or plants near a fan.
The first frame after Start, when there is no previous frame. Skip it.
Camera warm-up. Ignore the first second or two of frames.
7. Illustrative code (NOT RUN)

This is a sketch to show structure and Mat cleanup. I have not executed it. Treat it as a starting point and test it yourself.

js
// ILLUSTRATIVE, UNTESTED. Intended to run inside the Web Worker (see doc 03).
// state = { prev: cv.Mat|null, kernel: cv.Mat }  (kernel created once at init)

function processFrame(imageData, state, p) {
  const src = cv.matFromImageData(imageData);   // RGBA
  const gray = new cv.Mat();
  const blur = new cv.Mat();
  const diff = new cv.Mat();
  const mask = new cv.Mat();
  const dilated = new cv.Mat();
  const contours = new cv.MatVector();
  const hierarchy = new cv.Mat();
  const boxes = [];
  let motionArea = 0;

  try {
    cv.cvtColor(src, gray, cv.COLOR_RGBA2GRAY);
    cv.GaussianBlur(gray, blur, new cv.Size(p.blur, p.blur), 0, 0, cv.BORDER_DEFAULT);

    if (!state.prev) {                 // first frame: nothing to compare yet
      state.prev = blur.clone();
      return { boxes, motionArea, ratio: 0 };
    }

    cv.absdiff(state.prev, blur, diff);
    cv.threshold(diff, mask, p.threshold, 255, cv.THRESH_BINARY);
    cv.dilate(mask, dilated, state.kernel, new cv.Point(-1, -1), p.dilateIter);
    cv.findContours(dilated, contours, hierarchy, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE);

    for (let i = 0; i < contours.size(); i++) {
      const c = contours.get(i);       // returns a NEW Mat wrapper -> must delete
      const area = cv.contourArea(c);
      if (area >= p.minArea) {
        const r = cv.boundingRect(c);
        boxes.push({ x: r.x, y: r.y, w: r.width, h: r.height });
        motionArea += area;
      }
      c.delete();
    }

    state.prev.delete();               // replace the reference frame
    state.prev = blur.clone();         // clone, because blur is deleted below

    const ratio = motionArea / (src.cols * src.rows);
    return { boxes, motionArea, ratio };
  } finally {
    src.delete(); gray.delete(); blur.delete(); diff.delete();
    mask.delete(); dilated.delete(); hierarchy.delete(); contours.delete();
  }
}

// Once, at init:
//   state.kernel = cv.getStructuringElement(cv.MORPH_ELLIPSE, new cv.Size(5, 5));
// On Stop / worker shutdown: delete state.prev and state.kernel.

Things to check when you test this:

The blur kernel size is odd.
new cv.Size(...), new cv.Point(...), and cv.Scalar objects are plain JS wrappers. They do not need deleting in the docs I read. Verify in your build if memory grows.
The finally block runs even on the early return.
8. Sources for this document
OpenCV.js: Using OpenCV.js (5.0): https://docs.opencv.org/5.0/js_tutorials/js_setup/js_usage/js_usage.html
OpenCV.js: Using OpenCV.js (3.4.0): https://docs.opencv.org/3.4.0/d0/d84/tutorial_js_usage.html
OpenCV.js: Basic operations: https://docs.opencv.org/4.x/de/d06/tutorial_js_basic_ops.html
OpenCV.js: Smoothing: https://docs.opencv.org/5.x/dd/d6a/tutorial_js_filtering.html
OpenCV.js: Morphological transformations (3.4.20): https://docs.opencv.org/3.4.20/d4/d76/tutorial_js_morphological_ops.html
OpenCV.js: Contours getting started: https://docs.opencv.org/5.0/js_tutorials/js_imgproc/js_contours/js_contours_begin/js_contours_begin.html
OpenCV: Morphological transformations (concepts): https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html
OpenCV: Bounding rects and circles: https://docs.opencv.org/5.x/da/d0c/tutorial_bounding_rects_circles.html
OpenCV.js camera example source: https://sources.debian.org/src/opencv/4.5.1%2Bdfsg-5/doc/js_tutorials/js_assets/js_imgproc_camera.html

Note: your assigned entry point, https://docs.opencv.org/4.13.0/d5/d10/tutorial_js_root.html, returned a bot-detection block when I tried to fetch it. I used the other versions of the same OpenCV.js tutorials listed above. Function signatures are very stable across these versions, but confirm against the 4.13.0 pages in your browser before citing a version number in your write-up.
