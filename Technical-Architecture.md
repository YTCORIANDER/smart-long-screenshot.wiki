# Technical Architecture

## 1. Architecture Overview

Smart Long Screenshot is a Chrome Manifest V3 extension that captures a webpage or an internal scrollable container as a continuous image. Its architecture separates the user interface, capture orchestration, in-page DOM operations, image encoding, and preview/export experience.

This page describes the implementation found in the supplied source files. It does not assume additional libraries or servers.

```text
User
  |
  v
popup.html + popup.js
  | START / STOP (chrome.runtime.sendMessage)
  v
background.js (Manifest V3 service worker)
  | chrome.scripting.executeScript
  v
pageScript() in the active tab
  | detect / scroll / hide floating elements / read geometry
  v
chrome.tabs.captureVisibleTab() --> screenshot frames
  |
  +--> encodeContinuousPNG() --> PNG Blob
  |                                  |
  |                                  v
  +--------------------------> IndexedDB: latest capture
                                     |
                                     v
                              preview.html + preview.js
                                |               |
                                v               v
                           Download PNG    EXPORT_PDF message
                                                |
                                                v
                                         encodeSmartPDF()
                                                |
                                                v
                                         IndexedDB PDF Blob
                                                |
                                                v
                                           Download PDF
```

**Important distinction:** the background service worker orchestrates both capturing and encoding. There is no separate content-script file in the supplied package: the `pageScript()` function is injected into the target tab through `chrome.scripting.executeScript()`.

## 2. Project Structure

| File | Responsibility |
| --- | --- |
| `manifest.json` | Declares Manifest V3, extension permissions, popup, and background service worker. |
| `popup.html` | Provides the capture controls and progress interface. |
| `popup.js` | Starts/stops capture, displays progress, and communicates with the service worker. |
| `background.js` | Detects scroll targets, manipulates page state, captures frames, stitches PNG, creates PDF, persists capture data, and handles messages. |
| `preview.html` | Hosts the image/PDF preview and export controls. |
| `preview.js` | Loads saved captures, controls zoom, and initiates PNG/PDF downloads. |
| `README.md` | Project-level usage information. |
| `LICENSE` | Project license. |

The supplied extension has no external runtime JavaScript dependency listed in its manifest.

## 3. Manifest V3 and Permissions

The manifest declares `manifest_version: 3`, `popup.html` as the action popup, and `background.js` as the service worker.

| Permission | Role in this implementation |
| --- | --- |
| `activeTab` | Allows interaction with the user-selected active tab. |
| `scripting` | Supports injecting `pageScript()` into the webpage. |
| `tabs` | Supports tab lookup, screenshots, and opening the preview tab. |
| `downloads` | Declared for download-related functionality. |
| `storage` | Persists capture status and progress for the popup. |

The extension does not declare a persistent content script or a remote backend.

## 4. Main Components

### 4.1 Popup UI

`popup.js` requests the active tab using `chrome.tabs.query()` and sends a `START` message containing the tab ID and capture mode. It sends `STOP` when the user cancels.

Progress is read from `chrome.storage.local` (`captureStatus` and `captureProgress`) and updated using `chrome.storage.onChanged`. This lets the popup display the most recent capture status when reopened.

### 4.2 Background Service Worker

`background.js` coordinates capture jobs, prevents multiple jobs on the same tab, processes `START`, `STOP`, and `EXPORT_PDF` messages, and reports errors. A cancellation flag is checked during capture and encoding.

### 4.3 Injected Page Logic

The `pageScript(action, mode, requested)` function runs inside the webpage. Its actions initialize a scroll target, inspect or hide floating interface elements, collect PDF page-break hints, move the scroll position, read geometry, and restore the page after capture.

The implementation distinguishes scrolling within an element from scrolling the document. It records the original scroll position so it can restore page state in the `finally` cleanup path.

### 4.4 Preview UI

`preview.js` reads the latest capture from IndexedDB and displays it in `preview.html`. It supports zoom controls, including wheel/trackpad interactions, and offers PNG and PDF export. Export occurs on user request rather than automatically at the end of capture.

## 5. Capture Pipeline

The main capture sequence in `captureTab()` is:

1. Inject `pageScript()` to initialize the target scrollable region.
2. Probe for floating elements and apply GitHub-specific header handling.
3. Hide detected floating elements before capturing.
4. Collect document block positions as hints for PDF page breaks.
5. Scroll to each target position, wait for rendering, and reapply floating-element handling.
6. Read the actual scroll position and visible clipping geometry.
7. Capture the visible tab using `chrome.tabs.captureVisibleTab({ format: 'png' })`.
8. Save each frame with its geometry metadata.
9. Continue until the bottom is reached, scrolling no longer advances, the job is stopped, or the frame limit is reached.
10. Encode a continuous PNG, store it for preview, and open `preview.html`.

The current scroll step is calculated as approximately **45% of the visible region**, producing substantial overlap between neighboring frames. The capture loop also respects a minimum interval between screenshot API calls.

> The scroll percentage is an implementation detail of the inspected source, not a guarantee that all sites scroll by exactly that amount.

## 6. Image Stitching and PNG Encoding

`encodeContinuousPNG()` produces a single continuous PNG. Rather than constructing one enormous canvas containing the entire webpage, it uses an `OffscreenCanvas` sized to a captured region and streams PNG image rows through a `CompressionStream`.

The code uses `computeStitchBoundaries()` to choose boundaries between overlapping frames. This avoids drawing the same overlapping pixels twice and helps prevent repeated content at seams.

The encoder also writes PNG chunks and calculates CRC values in JavaScript. This architecture reduces dependence on an extremely tall canvas, which can exceed browser canvas limits on long pages.

## 7. PDF Generation

PDF export is performed on demand:

```text
Preview: Export PDF
        |
        v
chrome.runtime.sendMessage({ type: 'EXPORT_PDF' })
        |
        v
background.js: exportPreviewPDF()
        |
        v
encodeSmartPDF(frames, breakHints, job)
        |
        v
A4 page images + PDF serialization
        |
        v
Save PDF Blob to IndexedDB
        |
        v
preview.js downloads PDF
```

`encodeSmartPDF()` renders each A4 page with `OffscreenCanvas`, composites relevant frame slices, converts the page to JPEG, and serializes a PDF document. `choosePageBreaks()` uses captured element positions to select more suitable break locations where possible.

The PNG and PDF encoders share overlap-aware stitching boundaries, which helps maintain consistency between the two output formats.

## 8. Communication and Data Storage

Three mechanisms serve different purposes:

| Mechanism | Used for | Example |
| --- | --- | --- |
| `chrome.runtime.sendMessage()` | Commands and results between UI pages and service worker | `START`, `STOP`, `EXPORT_PDF` |
| `chrome.storage.local` | Lightweight status/progress state | `captureStatus`, `captureProgress` |
| IndexedDB | Larger binary capture data and frame metadata | Database `smart-long-screenshot-preview`, store `captures`, key `latest` |

The IndexedDB record may contain the PNG Blob, raw captured frames, page-break hints, creation time, and a generated PDF Blob. Using IndexedDB avoids treating large screenshot binaries as small popup settings.

## 9. Error Handling and Cleanup

The implementation includes several defensive behaviors:

- Reject a new `START` request when a capture job is already running for that tab.
- Allow cancellation through `STOP` and a shared job cancellation flag.
- Stop when scrolling no longer advances or the content bottom is reached.
- Limit the number of captured frames and respect screenshot API timing.
- Restore the target page's original state in a `finally` block, including when capture fails.
- Report capture errors through the message response and saved progress state.
- Display preview/export errors in the preview interface.

Cleanup is best-effort if the original tab navigates away during capture.

## 10. Architecture Design Decisions and Trade-offs

**Injected page function instead of a permanent content script.** The service worker invokes page operations only as needed. This keeps the package compact but requires explicit coordination for every capture action.

**Overlapping screenshots instead of non-overlapping slices.** Overlap provides flexibility for choosing seams and handling scrolling inaccuracies, at the cost of more frames and processing.

**OffscreenCanvas and streaming PNG encoding.** This avoids a single giant canvas but makes encoding and pixel handling more complex.

**Local preview before download.** Users can inspect the result and choose an output format. The cost is that frame data must be retained locally for later PDF conversion.

**PDF generation without an external PDF library.** The service worker assembles a PDF from rendered JPEG pages. This keeps runtime dependencies minimal but places more responsibility on the project's PDF serializer and pagination logic.

## 11. Current Scope and Limitations

The inspected source implements local capture, preview, and export; it does not implement a cloud storage service or server-side rendering. Because webpage structures vary, sticky elements, nested scroll containers, dynamically changing content, and browser capture constraints may still affect output quality. This document describes the code's intended architecture, not a claim that every website is supported without artifacts.

## 12. Related Wiki Pages

- [[Home]] — Project overview.
- [[How It Works]] — User-facing capture workflow.
- [[Image Stitching]] — Overlap, seams, and pixel-processing details.
- [[Technical Learning Reflection]] — Debugging lessons and practical examples.
