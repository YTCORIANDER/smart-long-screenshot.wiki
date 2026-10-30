<html>
<head>

</head>
<body>

<h1><span class="s1"><b>Smart Long Screenshot</b></span></h1>

<h3><span class="s1"><b>Technical Documentation &amp; Development Insights</b></span></h3>

<p class="p3">Welcome to the </span><span class="s1"><b>Smart Long Screenshot Wiki!</b></p>

<p class="p4">Smart Long Screenshot is a Chrome extension designed to capture long webpages and scrollable content that extend beyond the visible browser viewport.</p>

<p class="p4">The extension captures multiple overlapping screenshots, stitches them into a continuous image, and allows users to preview the result before exporting it as a PNG image or an A4 PDF.</p>

<p class="p5">This Wiki documents the technical concepts behind the project, the challenges encountered during development, and the lessons learned from solving real-world screenshot processing problems.</p>

<hr>

<h2><span class="s1"><b>📖 Documentation</b></span></h2>

<h3><span class="s1"><b>🔧 [[How It Works]]</b></span></h3>

<p class="p4">Learn how the extension captures and processes long webpages.</p>

<p class="p6">Topics include:</p>

<ul><li>Detecting scrollable containers.</li><li>Capturing multiple screenshots.</li><li>Calculating scrolling positions.</li><li>Combining overlapping frames.</li><li>Generating PNG and PDF outputs.</li></ul>

<h3><span class="s1"><b>🧩 [[Image Stitching]]</b></span></h3>

<p class="p4">Explore the image processing techniques used to combine screenshots into a continuous image.</p>

<p class="p6">Topics include:</p>

<ul><li>Image cropping.</li><li>Coordinate mapping.</li><li>Overlapping frames.</li><li>Seam selection.</li><li>Handling sticky headers.</li><li>Preventing duplicated or missing content.</li></ul>

<h3><span class="s1"><b>🐛 [[Technical Learning Reflection]]</b></span></h3>

<p class="p4">Read about the technical challenges I encountered while developing the extension and what I learned from debugging them.</p>

<p class="p6">This section focuses on:</p>

<ul><li>Repeated horizontal lines in screenshots.</li><li>Missing source code caused by sticky headers.</li><li>Incorrect screenshot cropping.</li><li>Overlapping image regions.</li><li>Root cause analysis and systematic debugging.</li></ul>

<p class="p4"><b>Key lesson:</b></span> Reliable image stitching is not simply about connecting screenshots. It requires preserving the correct pixels in the correct positions.</p>

<h3><span class="s1"><b>🏗️ [[Technical Architecture]]</b></span></h3>

<p class="p4">Understand the overall structure of the Chrome extension.</p>

<p class="p6">Topics include:</p>

<ul><li>Chrome Extension Manifest V3.</li><li>Background service worker.</li><li>Screenshot capture workflow.</li><li>Popup interface and progress tracking.</li><li>Interactive preview.</li><li>PNG and PDF export.</li></ul>

<hr>

<h2><span class="s1"><b>✨ Key Features</b></span></h2>



Feature | Description
-- | --
Long Screenshot Capture | Captures content beyond the visible viewport
Scrollable Container Detection | Supports webpages with internal scrolling regions
Overlapping Frame Stitching | Combines screenshots while reducing missing or duplicated content
Interactive Preview | Allows users to inspect screenshots before downloading
Trackpad Zoom | Supports pinch-to-zoom gestures in the preview
PNG Export | Exports a continuous long screenshot
PDF Export | Exports screenshots as A4 PDFs with smart page splitting
Capture Progress | Displays progress during screenshot capture and processing




<hr>

<h2><span class="s1"><b>💡 What Makes This Project Interesting?</b></span></h2>

<p class="p3">One of the biggest challenges in developing this extension was handling modern webpages with sticky headers, nested scroll containers, and dynamically positioned elements.</p>

<p class="p3">Initially, I attempted to resolve screenshot artifacts by modifying CSS properties.</p>

<p class="p3">However, I discovered that many of these issues were related to the screenshot stitching algorithm rather than the webpage’s visual styling.</p>

<p class="p3">This led me to explore several image processing concepts:</p>

<p class="p3"><b>Overlapping Frames</b></span> — Capturing shared content between consecutive screenshots.</p>

<p class="p3"><b>Seam Selection</b></span> — Choosing appropriate boundaries when combining overlapping frames.</p>

<p class="p3"><b>Occlusion Handling</b></span> — Avoiding screenshot regions where content is obstructed.</p>

<p class="p3"><b>Coordinate Mapping</b></span> — Aligning captured pixels with their corresponding positions in the original document.</p>

<p class="p4">These concepts helped me better understand how image processing techniques can be applied to practical software engineering problems.</p>

<hr>

<h2><span class="s1"><b>🎯 Purpose of This Wiki</b></span></h2>

<p class="p3">This Wiki serves as both technical documentation and a record of my learning experience.</p>

<p class="p3">My goal is not only to explain how Smart Long Screenshot works, but also to document the reasoning behind its design decisions and the debugging techniques used throughout development.</p>

<p class="p4">I hope these notes will be useful to anyone interested in Chrome extension development, image stitching, or software debugging.</p>

<hr>

<p class="p1"><b>Thanks for exploring Smart Long Screenshot!</b></p>

</body>
</html>