<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="README_CN.md" lang="zh-CN">简体中文</a> &nbsp;·&nbsp; <a href="RIGHTS.md">Copyright</a> &nbsp;·&nbsp; <a href="PRIVACY.md#english">Privacy</a>
</p>

![Design Notes — a hand sketches a gearbox on iPad beside the 3D model on Mac](assets/cover.jpg)

<p align="center">
  <a href="https://github.com/Milkdomeda/Design-Notes/issues/1#user-content-english"><strong>🚀 Apply for the Design Notes beta</strong></a><br>
  Leave a comment describing one mechanical design task you’d like to try.
</p>

[Download Mac Connector](https://designnotes.pages.dev/en/) · Text-to-CAD setup and manual installation for [Codex](CAD.md#codex) or [WorkBuddy](CAD.md#workbuddy)

<h1 align="center">Speak. Sketch. Refine.</h1>

<p align="center">
  Sketch a mechanical design on iPad and explain it as you draw.<br>
  An AI agent on your Mac builds the CAD model and sends it back to <strong>Design Notes</strong> for review.
</p>

## New jaws, same vise

How do you adapt a vise for round stock to center a triangular workpiece while keeping the base and lead screw?

<p align="center">
  <img src="assets/demos/vise-redesign.gif" alt="On iPad, the designer captures a top view, traces a triangle, points to the centerline and submits the change. The new jaws move together on the original base.">
</p>

Tap the **camera** in the 3D viewer to put the current view on the canvas. Use Apple Pencil to trace the triangle, mark its centerline and draw two arrows for the clamping direction. Compare the new jaws with your sketch, then watch the opposing threads on the lead screw move both jaws in sync.

## From a sketch to a planetary gearbox

### 1. Explain the drawing as it takes shape

Record while you sketch the shafts and gears. Design Notes puts speech, strokes and Pencil gestures on one timeline. When you say “this shaft,” the agent can match your words to the shaft you pointed at.

<p align="center">
  <img src="assets/demos/sketch-and-speak.gif" alt="A gearbox sketch takes shape stroke by stroke alongside the recording waveform, then the designer taps Send.">
</p>

### 2. Send the sketch to your Mac

Tap **Send**. The agent on your paired Mac uses Text-to-CAD to build a two-stage gearbox. Ask it to keep just one planetary stage, and the revised STEP file comes back to iPad.

<p align="center">
  <img src="assets/demos/ipad-mac-step.gif" alt="The sketch and recording travel to Mac. A two-stage gearbox changes to a single stage, the gears turn and the STEP file returns to iPad.">
</p>

### 3. Look inside the assembly

Tap **View 3D model**, select the impeller and hide it to see the gears underneath. Rotate the assembly, pick a face, edge or part, and describe the next change in the same conversation.

<p align="center">
  <img src="assets/demos/inspect-gearbox.gif" alt="The designer opens the returned gearbox, selects and hides the impeller, then zooms in on the planetary gears.">
</p>

## An RF shield box around an existing fixture

Start with top and side views of the fixture. Sketch the tray and enclosure over those views, mark the clearances and add the antenna and lining. In the finished assembly, the tray slides out with the door.

<p align="center">
  <img src="assets/demos/shield-box.gif" alt="The designer sketches an enclosure over two views of an OTA test fixture. The returned model opens to reveal the sliding tray.">
</p>

<details>
<summary><strong>What travels between iPad and Mac?</strong></summary>

| Direction | What moves between devices |
| --- | --- |
| iPad → Mac | Tap **Send** to submit a sketch, voice recording, transcript and pointing gestures. Add a photo, reference drawing or written instructions for context. |
| Mac → iPad | Review the agent’s questions, previews and STEP models alongside the original note. Reopen a previous model to compare revisions. |

</details>

---

**About the demos** · These silent clips combine iPad recordings, sketch replays and CAD animations. Transfers and mechanism motion are illustrated. Modeling time is condensed.

**Project access** · Design Notes is a closed-source iPad app for multimodal CAD input. The Mac Connector is available under Releases. The iPad app source and CAD files remain private. For a demo or licensing inquiry, open an issue with a short description of your use case. Please keep drawings and confidential details private.

[Milkdomeda](https://github.com/Milkdomeda) &nbsp;·&nbsp; [Related project — AI Mechanical 3DCAD Design Agent](https://github.com/Milkdomeda/ai-mechanical-3dcad-design-agent) &nbsp;·&nbsp; [© 2026 Milkdomeda. All rights reserved.](RIGHTS.md)
