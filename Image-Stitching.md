<html>
<head>

</head>
<body>

<h1><span class="s1"><b>Image Stitching</b></span></h1>

<h2><span class="s1"><b>Understanding Overlapping Frames, Seam Selection, and Occlusion Handling</b></span></h2>

<h2><span class="s1"><b>Overview</b></span></h2>

<p class="p3">Image stitching is one of the core technical components of <span class="s1"><b>Smart Long Screenshot</b></span>.</p>

<p class="p3">The extension captures multiple screenshots while scrolling through a webpage and combines them into a single continuous image.</p>

<p class="p3">Although this process may appear straightforward, accurate image stitching requires more than simply placing screenshots vertically.</p>

<p class="p3">Modern webpages often contain sticky headers, nested scrollable containers, fixed navigation elements, and dynamic layouts. These elements can interfere with screenshot capture and cause duplicated content, missing text, or visible stitching seams.</p>

<p class="p4">To address these challenges, Smart Long Screenshot uses several important techniques:</p>

<ul><li><span class="s1"><b>Coordinate Mapping</b></span> — Aligning screenshots with their corresponding positions in the document.</li><li><span class="s1"><b>Overlapping Frames</b></span> — Capturing shared content between consecutive screenshots.</li><li><span class="s1"><b>Seam Selection</b></span> — Choosing appropriate boundaries when joining frames.</li><li><span class="s1"><b>Image Cropping</b></span> — Removing unwanted pixels from captured regions.</li><li><span class="s1"><b>Occlusion Handling</b></span> — Reducing the impact of elements that obstruct content.</li></ul>

<p class="p5">This page explains the principles behind these techniques and how they work together.</p>

<hr>

<h2><span class="s1"><b>1. The Image Stitching Problem</b></span></h2>

<p class="p3">A browser screenshot API captures only the currently visible portion of a webpage.</p>

<p class="p3">For example, consider a webpage with a total height of 2,400 pixels and a visible viewport height of 600 pixels.</p>

<p class="p3">A single screenshot can capture only 600 pixels of content.</p>

<p class="p3">To capture the complete page, the extension must scroll and take multiple screenshots.</p>

<p class="p6">Conceptually:</p>


<pre><code class="language-text">Original Webpage
┌────────────────────────┐
│ Content Section 1      │
│                        │
├────────────────────────┤
│ Content Section 2      │
│                        │
├────────────────────────┤
│ Content Section 3      │
│                        │
├────────────────────────┤
│ Content Section 4      │
│                        │
└────────────────────────┘

Captured Frames
┌────────────┐
│ Frame A    │
└────────────┘
┌────────────┐
│ Frame B    │
└────────────┘
┌────────────┐
│ Frame C    │
└────────────┘
┌────────────┐
│ Frame D    │
└────────────┘</code></pre>


<p class="p1">The goal is to reconstruct the original document without losing or duplicating content.</p>

<p class="p1">However, the captured frames may overlap, and some portions may contain unwanted interface elements.</p>

<p class="p3">Therefore, the extension must determine both <span class="s1"><b>where each frame belongs</b></span> and <span class="s1"><b>which parts of each frame should be preserved</b></span>.</p>

<hr>

<h2><span class="s1"><b>2. Coordinate Mapping</b></span></h2>

<p class="p1">Coordinate mapping establishes the relationship between the visible screenshot and the complete document.</p>

<h3><span class="s1"><b>2.1 Viewport Coordinates vs. Document Coordinates</b></span></h3>

<p class="p1">A webpage has different coordinate systems.</p>

<p class="p1"><b>Viewport coordinates</b></span> describe positions relative to the visible browser area.</p>

<p class="p1"><b>Document coordinates</b></span> describe positions relative to the full scrollable content.</p>

<p class="p1">Suppose a screenshot is captured when the document has been scrolled down by 500 pixels.</p>

<p class="p1">An element appearing at vertical viewport coordinate <code>y = 100</code> corresponds approximately to document coordinate:</p>

<p class="p1">[<br>
Y_{\text{document}} = Y_{\text{viewport}} + S<br>
]</p>

<p class="p5">Where:</p>

<ul><li>(Y_{\text{document}}) is the element’s position in the full document.</li><li>(Y_{\text{viewport}}) is its position within the captured viewport.</li><li>(S) is the current scroll offset.</li></ul>

<p class="p1">For example:</p>

<p class="p1">[<br>
Y_{\text{document}} = 100 + 500 = 600<br>
]</p>

<p class="p1">This means the element belongs approximately 600 pixels from the top of the document.</p>

<h3><span class="s1"><b>2.2 Internal Scroll Containers</b></span></h3>

<p class="p1">Not every website scrolls through the main browser window.</p>

<p class="p1">Some websites use nested scrollable containers.</p>

<p class="p6">For these elements, the relevant scroll offset is:</p>


<pre><code class="language-javascript">const scrollPosition = element.scrollTop;</code></pre>


<p class="p1">Rather than:</p>


<pre><code class="language-javascript">const scrollPosition = window.scrollY;</code></pre>


<p class="p1">Using the wrong scroll offset can cause frames to be positioned incorrectly.</p>

<h3><span class="s1"><b>2.3 Why Coordinate Mapping Matters</b></span></h3>

<p class="p4">Incorrect coordinate mapping may result in:</p>

<ul><li>Missing sections.</li><li>Duplicated content.</li><li>Misaligned text.</li><li>Visible stitching seams.</li></ul>

<p class="p1"><b>Key principle:</b></span> Every screenshot must be associated with its actual position in the scrollable content.</p>

<p class="p5"><b>Implementation note:</b></span> The equation above is simplified. Real implementations must also account for the scroll container’s viewport position, cropping offsets, and the relationship between CSS pixels and captured image pixels.</p>

<hr>

<h2><span class="s1"><b>3. Overlapping Frames</b></span></h2>

<p class="p1">Overlapping frames allow consecutive screenshots to contain some of the same content.</p>

<p class="p1">This provides additional information that can be used during stitching.</p>

<h3><span class="s1"><b>3.1 Why Overlap Is Necessary</b></span></h3>

<p class="p1">Suppose the viewport height is 600 pixels.</p>

<p class="p6">If the extension scrolls exactly 600 pixels between captures, the frames have no overlap.</p>


<pre><code class="language-text">Frame A
┌──────────────────────┐
│ Content 1            │
│ Content 2            │
│ Content 3            │
└──────────────────────┘

Frame B
┌──────────────────────┐
│ Content 4            │
│ Content 5            │
│ Content 6            │
└──────────────────────┘</code></pre>


<p class="p1">This approach assumes the browser scrolls by exactly the requested amount.</p>

<p class="p1">However, actual scrolling may differ because of scroll limits, dynamic layouts, or other browser behavior.</p>

<p class="p1">Even small positioning errors can create gaps.</p>

<h3><span class="s1"><b>3.2 Using Overlapping Frames</b></span></h3>

<p class="p1">Instead, the extension can scroll by a smaller distance.</p>

<p class="p4">For example:</p>


<pre><code class="language-javascript">const viewportHeight = 600;
const scrollStep = viewportHeight * 0.45;</code></pre>


<p class="p1">This produces:</p>

<p class="p1">[<br>
\text{Scroll Step} = 600 \times 0.45 = 270<br>
]</p>

<p class="p1">The overlap is:</p>

<p class="p1">[<br>
\text{Overlap} = 600 - 270 = 330<br>
]</p>

<p class="p1">Therefore:</p>

<p class="p3">[<br>
\text{Overlap Ratio} = \frac{330}{600} \times 100 = 55%<br>
]</p>



Parameter | Value
-- | --
Viewport height | 600px
Scroll step | 270px
Overlap | 330px
Overlap ratio | 55%




<p class="p1">There is no single strategy that works perfectly for every webpage.</p>

<p class="p3">The appropriate approach depends on the page structure, scrolling behavior, and types of interface elements present.</p>

<hr>

<h2><span class="s1"><b>10. Conclusion</b></span></h2>

<p class="p1">Image stitching is a fundamental part of Smart Long Screenshot.</p>

<p class="p1">The process involves more than combining screenshots in sequence.</p>

<p class="p1">It requires accurate coordinate mapping, overlapping frames, careful cropping, and appropriate stitching boundary selection.</p>

<p class="p1">One of the most important lessons from this project is that <span class="s1"><b>capturing the correct content does not automatically guarantee a correct final image</b></span>.</p>

<p class="p1">Even when individual screenshots contain valid information, incorrect stitching decisions can introduce duplicated content, missing text, or visual artifacts.</p>

<p class="p1">By combining overlapping frames, scroll-position tracking, image cropping, and seam selection, Smart Long Screenshot reduces these problems and improves the completeness of captured documents.</p>

<p class="p4"><b>The central principle is simple: reliable image stitching depends on preserving the correct pixels from the correct frames at the correct positions.</b></p>

</body>
</html>