<html>
<head>

</head>
<body>

<h1><span class="s1"><b>How It Works</b></span></h1>

<h2><span class="s1"><b>Overview</b></span></h2>

<p class="p3">Smart Long Screenshot is a Chrome extension that captures content extending beyond the visible browser viewport.</p>

<p class="p3">Unlike a traditional screenshot tool, which captures only the currently visible screen, Smart Long Screenshot scrolls through the target content, captures multiple overlapping frames, and combines them into a continuous image.</p>

<p class="p3">The extension also provides an interactive preview where users can inspect the screenshot before exporting it as a PNG image or an A4 PDF.</p>

<p class="p4">This page explains the overall capture workflow and the main technical mechanisms behind the extension.</p>

<hr>

<h2><span class="s1"><b>1. Capture Workflow</b></span></h2>

<p class="p3">The screenshot process consists of six main stages:</p>

<p class="p5"><b>Detect → Capture → Scroll → Stitch → Preview → Export</b></p>


<pre><code class="language-text">┌───────────────────────────┐
│     User Starts Capture   │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ Detect Scrollable Content │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ Capture Visible Viewport  │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ Scroll to Next Position   │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ Capture Overlapping Frame │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ More Content Remaining?   │
└─────────────┬─────────────┘
              │
       Yes ───┴─── No
        │          │
        ▼          ▼
   Scroll Again   Stitch Frames
                       │
                       ▼
                  Open Preview
                       │
                       ▼
                  Export PNG/PDF</code></pre>


<p class="p1">Each stage has a specific responsibility.</p>

<p class="p3">The capture process focuses on collecting webpage content, while the stitching process determines how the captured frames should be combined.</p>

<hr>

<h2><span class="s1"><b>2. Detecting Scrollable Content</b></span></h2>

<p class="p1">One of the first challenges is identifying which element should be scrolled.</p>

<p class="p1">Not every webpage uses the browser window as its main scrolling area.</p>

<p class="p1">Some websites contain internal scrollable containers, especially documentation platforms, code viewers, and web applications.</p>

<p class="p5">The extension must distinguish between:</p>

<ul><li>The main document scrolling area.</li><li>Internal scrollable containers.</li><li>Fixed navigation elements.</li><li>Non-scrollable page components.</li></ul>

<h3><span class="s1"><b>Detecting Scrollable Elements</b></span></h3>

<p class="p6">A scrollable element typically satisfies the following condition:</p>


<pre><code class="language-javascript">element.scrollHeight &gt; element.clientHeight</code></pre>


<p class="p1">Where:</p>

<ul><li><code>scrollHeight</code> represents the total height of the element’s content.</li><li><code>clientHeight</code> represents the visible height of the element.</li></ul>

<p class="p4">The maximum vertical scroll distance can be calculated as:</p>


<pre><code class="language-javascript">const maxScroll = element.scrollHeight - element.clientHeight;</code></pre>


<p class="p1">This value helps determine how far the extension needs to scroll to capture the entire content.</p>

<h3><span class="s1"><b>Why This Matters</b></span></h3>

<p class="p1">If the extension scrolls the wrong element, it may repeatedly capture the same visible content.</p>

<p class="p4">Correct scroll-container detection is therefore essential for successful long screenshot generation.</p>

<hr>

<h2><span class="s1"><b>3. Capturing the Visible Viewport</b></span></h2>

<p class="p5">The extension uses the Chrome API:</p>


<pre><code class="language-javascript">chrome.tabs.captureVisibleTab();</code></pre>


<p class="p1">This API captures the currently visible browser tab.</p>

<p class="p1">However, it does not automatically capture the entire webpage.</p>

<p class="p1">To capture content extending beyond the viewport, the extension must repeatedly scroll and take screenshots.</p>

<p class="p1">Each captured screenshot is referred to as a <span class="s1"><b>frame</b></span>.</p>

<p class="p3">For example:</p>


<pre><code class="language-text">Frame 1 → Top section of the page
Frame 2 → Middle section of the page
Frame 3 → Lower section of the page
Frame 4 → Bottom section of the page</code></pre>


<p class="p1">The frames are temporarily retained for processing.</p>

<hr>

<h2><span class="s1"><b>4. Scrolling and Overlapping Frames</b></span></h2>

<p class="p4">Instead of scrolling exactly one viewport height between screenshots, the extension uses overlapping frames.</p>

<p class="p4">This means consecutive screenshots contain some of the same content.</p>

<p class="p5">For example:</p>


<pre><code class="language-javascript">const scrollStep = viewportHeight * 0.45;</code></pre>


<p class="p1">For a viewport height of 600 pixels:</p>


<pre><code class="language-text">Viewport Height: 600px
Scroll Step:     270px
Overlap:         330px</code></pre>


<p class="p1">This creates approximately 55% overlap between consecutive screenshots.</p>

<h3><span class="s1"><b>Why Use Overlapping Frames?</b></span></h3>

<p class="p1">Overlapping frames help reduce the risk of missing content.</p>

<p class="p1">They are particularly useful when a webpage contains sticky headers or dynamically positioned elements.</p>

<p class="p1">For example, source code hidden beneath a sticky toolbar in one frame may still be visible in another.</p>

<p class="p4">The additional overlapping content gives the stitching process more flexibility when selecting image regions.</p>

<hr>

<h2><span class="s1"><b>5. Tracking Scroll Positions</b></span></h2>

<p class="p1">Accurate image stitching requires knowing where each screenshot belongs within the original document.</p>

<p class="p5">For standard webpages, scrolling may be tracked through:</p>


<pre><code class="language-javascript">window.scrollY</code></pre>


<p class="p1">However, internal scrollable containers use their own scroll positions:</p>


<pre><code class="language-javascript">element.scrollTop</code></pre>


<p class="p1">The extension must use the appropriate coordinate system for the selected target.</p>

<p class="p3">For example:</p>


<pre><code class="language-text">Frame 1: scrollTop = 0
Frame 2: scrollTop = 270
Frame 3: scrollTop = 540
Frame 4: scrollTop = 810</code></pre>


<p class="p1">These values describe the approximate vertical positions of the captured content.</p>

<h3><span class="s1"><b>Why Use Actual Scroll Positions?</b></span></h3>

<p class="p1">Browsers do not always scroll by exactly the requested distance.</p>

<p class="p4">The final scroll position may be affected by:</p>

<ul><li>Reaching the bottom of the document.</li><li>Scroll limits.</li><li>Dynamic layout changes.</li><li>Internal scrolling behavior.</li></ul>

<p class="p5">Using the actual scroll position helps the extension place captured frames more accurately.</p>

<hr>

<h2><span class="s1"><b>6. Image Cropping</b></span></h2>

<p class="p1">The browser screenshot may contain elements outside the desired content area.</p>

<p class="p4">These can include:</p>

<ul><li>Container borders.</li><li>Sticky toolbars.</li><li>Fixed navigation bars.</li><li>Shadows.</li><li>Scrollable container boundaries.</li></ul>

<p class="p1">The extension uses cropping to reduce unwanted pixels.</p>

<p class="p1">For certain internal scrollable containers, a small amount of content near the top and bottom edges may be excluded to avoid repeatedly capturing interface boundaries.</p>

<p class="p6">For example:</p>


<pre><code class="language-text">Original Capture
┌────────────────────────┐
│ Container Border       │ ← Crop
├────────────────────────┤
│                        │
│ Actual Document        │
│ Content                │
│                        │
├────────────────────────┤
│ Container Border       │ ← Crop
└────────────────────────┘</code></pre>


<p class="p1">Cropping helps isolate the relevant document content before stitching.</p>

<hr>

<h2><span class="s1"><b>7. Image Stitching</b></span></h2>

<p class="p4">After capturing the required frames, the extension combines them into a continuous image.</p>

<p class="p4">This process is called <span class="s1"><b>Image Stitching</b></span>.</p>

<p class="p4">The main challenge is that consecutive screenshots contain overlapping content.</p>

<p class="p5">If the overlapping regions are not handled correctly, the final image may contain:</p>

<ul><li>Repeated text.</li><li>Missing lines.</li><li>Duplicated headers.</li><li>Visible horizontal seams.</li><li>Misaligned content.</li></ul>

<h3><span class="s1"><b>Stitching Strategy</b></span></h3>

<p class="p4">The extension uses the recorded scroll positions and overlapping regions to determine how the frames should be combined.</p>

<p class="p6">Conceptually:</p>


<pre><code class="language-text">Frame A
┌──────────────────────┐
│ Content 1            │
│ Content 2            │
│ Content 3            │
│ Content 4            │
└──────────────────────┘

Frame B
┌──────────────────────┐
│ Content 3            │
│ Content 4            │
│ Content 5            │
│ Content 6            │
└──────────────────────┘

Final Image
┌──────────────────────┐
│ Content 1            │
│ Content 2            │
│ Content 3            │
│ Content 4            │
│ Content 5            │
│ Content 6            │
└──────────────────────┘</code></pre>


<p class="p1">The goal is to preserve each section of the document without unnecessary duplication.</p>

<h3><span class="s1"><b>Seam Selection</b></span></h3>

<p class="p1">The stitching process must select appropriate boundaries between overlapping frames.</p>

<p class="p1">This is especially important when sticky elements obscure part of a screenshot.</p>

<p class="p4">By choosing a suitable stitching boundary, the extension can preserve unobstructed content from neighboring frames.</p>

<hr>

<h2><span class="s1"><b>8. Handling Sticky Headers</b></span></h2>

<p class="p1">Modern websites often contain elements that remain visible while the page scrolls.</p>

<p class="p5">Examples include:</p>

<ul><li>Navigation bars.</li><li>File toolbars.</li><li>Sticky section headers.</li><li>Floating controls.</li></ul>

<p class="p1">These elements can interfere with long screenshot generation.</p>

<p class="p1">For example, a sticky toolbar may appear at the top of every captured frame.</p>

<p class="p1">Simply hiding the toolbar does not always resolve the problem because the stitching process may still select an obstructed image region.</p>

<p class="p5">The extension reduces these issues through a combination of:</p>

<ul><li>Capture-region cropping.</li><li>Overlapping frames.</li><li>Scroll-position tracking.</li><li>Improved stitching boundaries.</li></ul>

<p class="p4">These techniques help preserve content while reducing repeated interface elements.</p>

<hr>

<h2><span class="s1"><b>9. Capture Progress Tracking</b></span></h2>

<p class="p1">Long screenshot capture may involve many frames, particularly on large documentation pages.</p>

<p class="p1">To provide feedback during this process, the extension displays a progress indicator.</p>

<p class="p6">The workflow is divided into three stages.</p>



Stage | Progress Range | Description
-- | -- | --
Capturing | 0–80% | Scrolling and capturing screenshot frames
Encoding PNG | 82–98% | Processing frames and generating the image
Preparing Preview | 99–100% | Preparing the preview interface




<h3><span class="s1"><b>Capture Progress</b></span></h3>

<p class="p3">During capture, progress is estimated using the current scroll position relative to the maximum scroll distance.</p>

<p class="p4">Conceptually:</p>


<pre><code class="language-text">Capture Progress =
Current Scroll Position / Maximum Scroll Position</code></pre>


<h3><span class="s1"><b>Encoding Progress</b></span></h3>

<p class="p3">During image processing, progress can be estimated using the number of frames already processed.</p>


<pre><code class="language-text">Encoding Progress =
Processed Frames / Total Frames</code></pre>


<p class="p1">This provides users with more meaningful feedback than a simple loading animation.</p>

<hr>

<h2><span class="s1"><b>10. Interactive Preview</b></span></h2>

<p class="p4">Once screenshot processing is complete, the extension opens an interactive preview.</p>

<p class="p4">The preview allows users to inspect the result before downloading it.</p>

<p class="p5">Supported interactions include:</p>

<ul><li>Zoom In.</li><li>Zoom Out.</li><li>Fit Width.</li><li>100% Zoom.</li><li>Trackpad pinch-to-zoom.</li><li>Vertical scrolling.</li></ul>

<p class="p1">The preview is particularly useful for checking whether long screenshots contain missing content, duplicated elements, or stitching artifacts.</p>

<hr>

<h2><span class="s1"><b>11. Exporting PNG and PDF</b></span></h2>

<p class="p4">After reviewing the screenshot, users can select the desired export format.</p>

<h3><span class="s1"><b>PNG Export</b></span></h3>

<p class="p4">PNG export generates a continuous image containing the captured document.</p>

<p class="p5">This format is useful for:</p>

<ul><li>Long webpage screenshots.</li><li>Source code documentation.</li><li>Visual comparisons.</li><li>Sharing screenshots.</li></ul>

<h3><span class="s1"><b>PDF Export</b></span></h3>

<p class="p4">PDF export generates an A4 document using smart page splitting.</p>

<p class="p4">Instead of requiring a separate capture, the PDF is generated from the existing screenshot data.</p>

<p class="p4">This allows users to choose between PNG and PDF without repeating the capture process.</p>

<h3><span class="s1"><b>Export Workflow</b></span></h3>


<pre><code class="language-text">        Completed Capture
                │
                ▼
        Interactive Preview
                │
        ┌───────┴───────┐
        ▼               ▼
    Export PNG      Export PDF
        │               │
        ▼               ▼
  Continuous Image   A4 Pages</code></pre>


<hr>

<h2><span class="s1"><b>12. Summary</b></span></h2>

<p class="p3">Smart Long Screenshot combines browser automation, scrolling calculations, image processing, and an interactive user interface to capture long webpages.</p>

<p class="p4">The overall process can be summarized as:</p>

<ol start="1"><li>Detect the correct scrollable content.</li><li>Capture the visible viewport.</li><li>Scroll through the document using overlapping frames.</li><li>Record actual scrolling positions.</li><li>Crop unwanted interface elements.</li><li>Stitch the frames into a continuous image.</li><li>Display the result in an interactive preview.</li><li>Export the screenshot as PNG or PDF.</li></ol>

<p class="p3">The most important technical challenge is ensuring that the final image preserves the original document without duplicated, missing, or obscured content.</p>

<p class="p5">By combining coordinate mapping, overlapping frames, image cropping, and seam selection, the extension provides a more reliable approach to long screenshot generation.</p>

</body>
</html>