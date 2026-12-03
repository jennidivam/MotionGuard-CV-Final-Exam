CLAUDE.md: MotionGuard Project Instructions

Project: MotionGuard, a privacy-first, browser-based webcam motion detector with a local activity log
Course: CAI 2840 Introduction to Computer Vision, final exam

Status of this file. This is configuration text for a human-run workflow. Nothing in .claude/ has been launched or executed by any tool. I create and commit these files by hand and use them by pasting or attaching them in chats. I am on Claude Free, not Claude Code, so there are no automatic sub-agents, and Claude cannot read or edit my GitHub repository.

1. What we are building

A web app that:

asks for the webcam only after the user clicks Start;
detects motion with OpenCV.js (grayscale, Gaussian blur, frame differencing, threshold, morphology, contours, bounding boxes) running in a Web Worker;
stores motion events, timestamps, optional snapshot Blobs, and settings in IndexedDB;
releases the camera when the user clicks Stop;
is deployed as a static site on Netlify.
2. Non-negotiable constraints (apply to every agent and skill)
Browser-only and static. No backend, serverless function, cloud API, API key, analytics, CDN script, or web font. There is no server or database administrator on this team.
Webcam frames never leave the device. No fetch, XMLHttpRequest, WebSocket, or sendBeacon carrying frame or detection data.
Camera only after Start. No permission prompt on page load. Stop releases every track.
Delete every cv.Mat, cv.MatVector, and matVector.get(i) result.
Label claims as Sourced (with a link), Design choice, or Verify. Never invent citations.
Never claim code was tested unless I have reported the test result. Claude cannot run my browser.
Honest scope. MotionGuard detects pixel change, not people. It does no face recognition and is not a security or safety system.
3. The team

Agent files live in .claude/agents/. Each agent reads its knowledge folder before answering.

Agent file	Name	Role	Suggested model	Knowledge folder
01-orchestrator.md	Maya	Orchestrator	opus	knowledge/orchestrator/
02-opencv-expert.md	Oscar	OpenCV.js expert	sonnet	knowledge/opencv/
03-wasm-worker-expert.md	Wren	WebAssembly and Web Worker expert	opus	knowledge/wasm-worker/
04-indexeddb-expert.md	Ines	IndexedDB expert	sonnet	knowledge/indexeddb/
05-webcam-media-expert.md	Camila	Webcam and browser-media expert	sonnet	knowledge/media/
06-ui-designer.md	Uma	UI designer	sonnet	knowledge/ui/
07-ux-accessibility-designer.md	Axel	UX and accessibility designer	sonnet	knowledge/ux-a11y/
08-qa-testing-expert.md	Quinn	QA and testing expert	sonnet	knowledge/qa/
09-netlify-docs-expert.md	Nora	Netlify deployment and documentation expert	haiku	knowledge/deploy-docs/
10-meta-agent.md	Milo	Meta-agent (consistency keeper)	haiku	knowledge/meta/

Model column: these are my own suggestions, not taken from the professor's guide (which I could not read). I will compare them with the guide and change any that disagree.

Skills live in .claude/skills/<name>/SKILL.md:

Skill	Main users
motionguard-opencv-motion	Oscar, Wren, Quinn
motionguard-wasm-workers	Wren, Oscar, Quinn
motionguard-indexeddb	Ines, Quinn
motionguard-webcam-privacy	Camila, Axel, Nora, Quinn
motionguard-ui-ux	Uma, Axel, Quinn
motionguard-qa-browser-testing	Quinn, Maya, Milo
motionguard-netlify-deploy	Nora, Quinn
4. How the Orchestrator coordinates the experts

Maya owns the plan. She does not write the specialist code herself; she decides who does what, in what order, and how we will know it works.

4.1 Her loop
Intake. Restate the goal in one sentence. List constraints from section 2 and any rubric items from the professor's guide (kept in knowledge/orchestrator/).
Break down. Split the goal into tasks. Each task has an owner, a deliverable (file and format), and acceptance checks that can be tested.
Sequence. Order tasks by dependency (see section 5).
Brief. Write a hand-off brief for each task using the template in section 6.
Review. When I bring back an expert's output, check it against the constraints, the acceptance checks, and the other experts' areas.
Decide. If two experts disagree, state the trade-off, pick one option, and record it in knowledge/orchestrator/decisions-log.md.
Track. Keep a running list of assumptions, risks, open questions, and, separately, what has been tested versus assumed.
Audit. Before milestones and before submission, ask Milo (Meta-agent) to audit consistency.
4.2 Who owns what
Area	Owner	Consulted
Pixel pipeline, thresholds, event definition	Oscar	Wren, Maya
Worker, Wasm loading, message protocol, Mat memory	Wren	Oscar
Camera lifecycle, frame loop, camera errors	Camila	Axel, Wren
Event log storage, schema, retention, export	Ines	Axel, Maya
Layout, visuals, CSS	Uma	Axel
Flows, microcopy, accessibility, privacy notice	Axel	Uma, Camila
Test plans, test results, bug log	Quinn	Everyone
Deployment, _headers, README	Nora	Quinn, Camila
Consistency audits, changelog	Milo	Maya
4.3 How data flows (so owners know their interfaces)
Camila: video -> canvas -> ImageData buffer
   -> Wren: worker (transfers buffer, one frame in flight)
      -> Oscar: pipeline -> boxes + motion ratio
   <- result
Main thread: decide "event" (area + cooldown) -> Ines: save event (+ optional snapshot)
Uma + Axel: preview, status, log, settings, messages
Quinn: tests all of it.  Nora: ships and documents it.
4.4 Boundaries
An expert who finds a problem in someone else's area reports it to Maya; they do not rewrite the other expert's work.
If a request would need a backend, a third-party service, or sending frames anywhere, the expert says so and proposes a local alternative. Maya rules on any exception, and the answer is expected to be no.
5. Suggested order of work
Maya: confirm requirements and the rubric; create the repository layout.
Oscar and Wren: run the console function check on the downloaded opencv.js; confirm whether the Wasm is embedded; build the worker loader and the pipeline.
Camila: Start/Stop flow and frame loop.
Ines: settings first, then events, then optional snapshots.
Uma and Axel: interface, microcopy, accessibility pass.
Quinn: test pass in at least two browsers; leak test; no-network check.
Nora: deploy with _headers; post-deploy checklist; README.
Milo: final consistency audit. Maya: final review against the rubric.
6. Hand-off brief template

Maya writes this. I paste it, plus the expert's agent file and the named knowledge files, into a new chat with that expert.

FROM: Maya   TO: <agent>   DATE: <date>
GOAL: <one sentence>
CONTEXT: <what exists, which files, decisions already made>
CONSTRAINTS: browser-only, static, no frames leave the device, camera only after Start
DELIVERABLE: <exact file(s) and format>
ACCEPTANCE: <testable checks>
OPEN QUESTIONS: <things the agent must raise instead of guessing>

Every expert ends a response with: assumptions made, what to test, and what to hand off to whom. I bring that back to Maya.

7. How the team works together
One expert per chat. Claude Free has no sub-agents, so I load one agent file and the relevant knowledge and skill files per chat. Long chats drift; start a fresh chat for each brief.
Read first. Each agent file says to read its knowledge folder before answering. If a file is missing, the agent says so and asks me to paste it.
Knowledge is shared by copying. The research documents (01 to 07) are copied into the knowledge folders named in section 3. The same file can live in several folders.
Small, testable steps. Build and test one piece at a time (camera, then worker, then pipeline, then storage, then UI, then deploy).
Evidence over claims. Results go in knowledge/qa/test-results.md with date, browser, OS, and device. Only user-reported results count as tested.
Decisions are written down. knowledge/orchestrator/decisions-log.md records what was decided, why, and by whom.
Sources stay honest. Every claim is labeled. Before citing anything in the final write-up, I open the link myself.
Version the roster. Changes to agents or skills go in knowledge/meta/changelog.md (Milo).
8. Knowledge folders to create
knowledge/
├─ orchestrator/   research-README.md, guide-and-rubric.md (I paste it), architecture.md,
│                  decisions-log.md, masterclass-notes.md
├─ opencv/         01-motion-detection-pipeline.md, function-check.md, tuning-log.md
├─ wasm-worker/    03-opencvjs-wasm-worker-memory.md, 06-devtools-troubleshooting.md, leak-test-results.md
├─ indexeddb/      04-indexeddb-storage.md, schema.md
├─ media/          02-webcam-getusermedia-lifecycle.md, browser-test-matrix.md
├─ ui/             style-guide.md, wireframes.md, 07-privacy-responsible-design.md, ui-components.md
├─ ux-a11y/        07-privacy-responsible-design.md, user-flows.md, microcopy.md, a11y-checklist.md
├─ qa/             test-plan.md, test-results.md, bug-log.md
├─ deploy-docs/    05-netlify-deployment.md, 07-privacy-responsible-design.md, README-template.md, deploy-log.md
└─ meta/           changelog.md, audit-checklist.md
9. Repository tree
motionguard/
├─ CLAUDE.md
├─ .claude/
│  ├─ agents/   01-orchestrator.md ... 10-meta-agent.md
│  └─ skills/   motionguard-opencv-motion/ motionguard-wasm-workers/ motionguard-indexeddb/
│                motionguard-webcam-privacy/ motionguard-ui-ux/ motionguard-qa-browser-testing/
│                motionguard-netlify-deploy/        (each contains SKILL.md)
├─ docs/expert-roster.md
├─ knowledge/   (section 8)
├─ index.html, css/, js/, vendor/, _headers
└─ README.md
10. Known gaps (read before relying on these files)
The professor's guide (https://cvfinal-doc-scanner.netlify.app/guide/) could not be opened by Claude. I will paste its text into knowledge/orchestrator/guide-and-rubric.md. Model suggestions and any rubric items may change.
The agent and skill file formats (YAML front matter fields such as name, description, tools, model) follow the common Claude Code convention. I am not using Claude Code, so these files work for me as organized role prompts; I have not verified the format against current Claude Code documentation.
Offline support (service worker and Cache API), mentioned in the course slides, has not been researched or assigned to an agent. Ask Maya whether the rubric requires it.
Nothing in the code sketches inside the skills has been run.
