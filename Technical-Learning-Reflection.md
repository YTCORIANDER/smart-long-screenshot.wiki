# Technical Learning Reflection

*What I Learned About Image Processing and Debugging While Developing a Long Screenshot Tool*

**Project:** Smart Long Screenshot — Chrome Extension

**Focus:** Image cropping, coordinate mapping, overlapping frames, seam selection, occlusion handling, and root cause analysis.

## 1. Project Background

While developing Smart Long Screenshot, a Chrome extension, I encountered several challenges related to capturing and stitching long webpage screenshots:

- Repeated horizontal lines appearing throughout long screenshots.
- Sticky headers appearing multiple times in the final image.
- Source code lines being obscured by fixed toolbars.
- Duplicated or missing content after stitching screenshots together.
- Visible stitching seams appearing in exported PDF documents.

Initially, I assumed these problems were mainly caused by CSS properties such as position: sticky, position: fixed, and z-index. My first approach was therefore to hide fixed elements or modify their CSS properties during screenshot capture.

However, after testing different solutions, I realized that modifying CSS alone could not completely resolve these issues. Even if a sticky header is successfully hidden, visual artifacts may still appear if the screenshot algorithm uses incorrect cropping regions or repeatedly renders overlapping pixels.

This experience helped me realize that generating long screenshots involves much more than simply combining multiple images. It requires an understanding of image processing, coordinate calculations, and algorithm design.

## 2. Image Cropping

One of the first concepts I learned was the importance of image cropping.

Browser screenshot APIs capture the currently visible webpage rather than automatically extracting only the document content. When the target content is located inside an internal scrollable container, screenshots may include unwanted elements such as container borders, fixed navigation bars, shadows, and edges of scrollable regions.

If these pixels are not properly excluded, they may repeatedly appear in the final stitched image.

To address this problem, I adjusted the screenshot cropping region by removing approximately 6 pixels from both the top and bottom edges of the internal scrollable container. This reduced the likelihood of unwanted interface elements appearing in the final screenshot.

### What I Learned

Image cropping is not only used to resize images. It can also help isolate relevant content and eliminate unnecessary visual information before further image processing. Cropping must be applied carefully: removing too many pixels could also remove valid document content.

## 3. Coordinate Mapping

During development, I discovered that not every website scrolls through the main browser window. Some websites use internal scrollable containers.

This means that window.scrollY does not necessarily represent the actual scrolling position of the target document. For an internal scrollable container, the program needs to use element.scrollTop to obtain the relevant scroll position.

The extension then uses this information to calculate where each captured screenshot belongs within the complete document. If these coordinates are inaccurate, the final stitched image may contain duplicated, missing, or misaligned content, even when the individual screenshots appear correct.

A simplified relationship is:

```text
Document Y = Viewport Y + Scroll Offset
```

In practice, the container's position within the viewport, crop offsets, and device pixel ratio must also be considered.

### What I Learned

Accurate coordinate mapping is essential for image stitching. The program must know where each screenshot belongs within the original document to combine the images correctly.

## 4. Overlapping Frames

Overlapping frames was one of the most important image processing concepts I learned during this project.

Long screenshot tools typically capture multiple images while scrolling through a webpage. If the scrolling distance is exactly equal to the viewport height, consecutive screenshots have no overlapping content. This approach can be vulnerable to scrolling inaccuracies, sticky toolbars, and dynamic webpage layouts.

A better approach is to allow consecutive screenshots to share part of the same content.

For example, consider a viewport with a height of 600 pixels:

| Parameter | Value |
| --- | --- |
| Viewport height | 600px |
| Scroll distance | 270px |
| Overlapping region | 330px |
| Overlap percentage | 55% |

The overlap is calculated as:

```text
Overlap = Viewport Height - Scroll Distance
        = 600 - 270
        = 330px
```

With this approach, the same section of the webpage may appear in multiple screenshots. Even if a sticky header obscures part of the content in one screenshot, another screenshot may still contain the complete information.

### What I Learned

Overlapping frames improve content coverage and provide additional image regions that can be used during stitching. However, increasing the overlap does not automatically guarantee accurate results. The algorithm must also determine which parts of the overlapping screenshots should be preserved. More overlap also means additional frames, processing time, and memory usage.

## 5. Seam Selection

Seam selection refers to choosing an appropriate boundary within the overlapping region of two consecutive screenshots. This was a key concept in solving the missing-content problem.

### Example: A Repeated GitHub Sticky Header

When capturing a GitHub source code page, a sticky header could reappear in the middle of the stitched image. In the problematic capture, lines 10–14 were missing at the transition between frames.

The comparison below is an illustrative reconstruction, not an unmodified screenshot of the original bug.

Illustrative comparison of repeated sticky header versus complete source code

*Figure 1. Problem vs. expected result. Left: a repeated sticky header interrupts the stitched screenshot. Right: the expected output retains all source code lines, with lines 10–14 highlighted.*

Imagine that Frame A contains lines 1–20 and Frame B contains lines 10–30. If the top of Frame B is obscured by a sticky toolbar, using that part of Frame B in the final output can discard code that was correctly visible in Frame A.

```text
Frame A: Lines 1–20 (lines 10–14 visible)
Frame B: Lines 10–30 (lines 10–14 obstructed)

```

```text
Incorrect seam: replaces valid lines with obstructed pixels
Better seam:    keeps visible lines from Frame A and continues with Frame B
```

To address this issue, I adjusted the overlap ratio and improved the stitching boundary selection strategy. These changes resolved the missing-line problem in my testing.

### What I Learned

Image stitching is not simply about placing screenshots vertically. The algorithm must determine which pixels should be preserved and where consecutive frames should be joined. Proper seam selection can reduce duplicated content, visible stitching artifacts, and missing information.

## 6. Occlusion Handling

Occlusion occurs when one visual element blocks another. For example, a sticky header may remain fixed at the top of a webpage while the content underneath continues to scroll.

Initially, I attempted to solve this issue by hiding these elements through CSS modifications. However, this approach did not always resolve missing content in the final stitched screenshot. Even after modifying a header's appearance, the stitching algorithm may still select a screenshot region containing obstructed content or use an incorrect boundary.

A more effective principle is to prefer unobstructed regions when multiple screenshots contain the same content:

- Frame A contains the complete source code.
- Frame B contains the same code, but part of it is obscured by a sticky header.
- The final screenshot should preserve the unobstructed content from Frame A whenever possible.

My implementation primarily reduces occlusion-related problems through overlapping frames and improved seam selection rather than using a complete computer-vision algorithm to automatically detect every obstruction.

### What I Learned

Occlusion handling is not simply about hiding elements that block content. More importantly, it involves avoiding obstructed image regions when constructing the final screenshot.

## 7. Duplicate Pixel Rendering

Another issue I encountered occurred during PDF export. Because consecutive screenshots contain overlapping regions, the same content may appear in multiple captured frames. If the stitching algorithm does not handle these regions correctly, the same content may be rendered multiple times.

For example:

```text
Frame A: Content 1, Content 2, Content 3, Content 4
Frame B: Content 3, Content 4, Content 5, Content 6

Correct:   Content 1, 2, 3, 4, 5, 6
Incorrect: Content 1, 2, 3, 4, 3, 4, 5, 6
```

When overlapping regions contain container borders or fixed interface elements, the output may also contain repeated horizontal lines.

To address this problem, I improved the PDF stitching process by:

- Using the actual scrollTop value to calculate screenshot positions.
- Determining which content region each screenshot should contribute.
- Preventing later frames from unnecessarily overwriting content that had already been rendered.
- Combining these improvements with image cropping to reduce unwanted borders and fixed interface elements.

### What I Learned

Image stitching requires more than arranging screenshots in the correct order. It also requires careful handling of overlapping regions to prevent the same pixels or content from being rendered multiple times.

## 8. PDF Pagination and Text-Line Protection

Another issue appeared when exporting the captured content as a multi-page PDF. A line of text could be split between the bottom of one page and the top of the next, even when the stitched screenshot itself was correct.

The existing pagination logic relied on block-level boundaries, such as paragraphs and table rows. When it could not find a suitable boundary, it could fall back to a fixed-height cut. These boundaries did not reliably protect individual text lines.

To improve this, I used DOM Range measurements to collect text-line rectangles during each screenshot capture. These measurements include text inside ordinary paragraphs as well as div, span, and code elements. Collecting the positions while scrolling helps the exporter use geometry associated with the frames that supply the final screenshot pixels.

During PDF export, the pagination algorithm checks whether a proposed page boundary intersects a text line. Where a safe boundary is available, it moves the boundary upward so that the complete line appears on the next page. The PDF retains its A4 page size and image scale, with whitespace left at the bottom when needed. Long code blocks and tables can span multiple pages while their individual text lines remain protected.

### What I Learned

Screenshot stitching and PDF pagination require separate boundary decisions. Stitching determines which captured pixels to preserve and where frames should join. Pagination determines where the resulting content should be divided into pages. A correctly stitched screenshot can still produce unreadable page transitions if pagination ignores text-line positions.

A small amount of whitespace is preferable to splitting a readable line of text between two pages. This helped me understand that preserving readability can be more important than filling every page completely.

### Validation and Limitations

JavaScript syntax checks and 13 pagination test scenarios passed, including different device pixel ratios, overlapping text columns, long blocks, exact boundaries, and final-row preservation. End-to-end validation on the original webpage remains pending.

This approach protects measurable DOM text; it does not detect text embedded in images or canvas content. If overlapping content forms a continuous protected region taller than a page, a safe page boundary may still be unavailable. Existing captures must be taken again to include the new text-line measurements.

## 9. Root Cause Analysis

Root cause analysis was probably the most valuable software engineering lesson I learned during this project.

Initially, I focused primarily on the visible symptoms of each problem. When a sticky header appeared repeatedly, I tried hiding it. When horizontal lines appeared, I tried removing CSS borders. When source code was obscured, I tried modifying position: sticky.

However, these approaches did not completely solve the problems. Eventually, I began investigating the screenshot processing algorithm itself. I realized that the underlying issues were not necessarily caused by the webpage elements, but by how the extension cropped, positioned, and stitched the captured images.

| Visible Problem | Possible Underlying Cause |
| --- | --- |
| Repeated sticky headers | Multiple frames contain the same fixed interface elements |
| Missing source code lines | The stitching algorithm selects an obstructed image region |
| Repeated horizontal lines | Incorrect cropping or duplicated pixel rendering |
| Misaligned content | Incorrect scroll coordinate mapping |
| Visible PDF stitching seams | Improper handling of overlapping regions |

This experience taught me to distinguish between symptoms and root causes.

### What I Learned

Effective debugging is not about repeatedly modifying code until something works. Instead, it involves a systematic process:

- Observe and clearly define the problem.
- Investigate possible causes.
- Develop a testable hypothesis.
- Modify the relevant part of the implementation.
- Test whether the modification resolves the issue.
- Reevaluate the hypothesis if the problem persists.

This approach helped me become more systematic and analytical when solving technical problems.

## 10. Summary of Technical Concepts

| Technical Concept | Purpose |
| --- | --- |
| Image Cropping | Remove unwanted regions from captured screenshots |
| Coordinate Mapping | Map scrolling positions to image coordinates |
| Overlapping Frames | Allow consecutive screenshots to share content |
| Seam Selection | Choose appropriate boundaries within overlapping regions |
| Occlusion Handling | Avoid using pixels obscured by floating or sticky elements |
| Image Stitching | Combine multiple screenshot frames into one continuous image |
| Duplicate Pixel Rendering | Prevent the same content from being rendered multiple times |
| Root Cause Analysis | Identify underlying technical causes rather than only addressing visible symptoms |

## 11. Final Reflection

Through developing Smart Long Screenshot, I gradually developed a deeper understanding of the image processing techniques involved in generating long screenshots.

Before starting this project, I assumed that creating a long screenshot was relatively straightforward: scroll through a webpage, capture multiple screenshots, and combine them into one image.

However, during development, I discovered that even when individual screenshots appear correct, the final output can still contain duplicated content, missing source code, and visible stitching seams.

This experience taught me that reliable image stitching requires accurate coordinate calculations, appropriate overlapping regions, and careful stitching boundary selection.

One of the most valuable parts of this learning experience was the shift in my problem-solving approach. Initially, I focused on modifying CSS properties to address visible issues. Later, I began investigating the underlying screenshot cropping and image stitching algorithms.

Through this process, I learned about technical concepts such as Overlapping Frames, Seam Selection, and Occlusion Handling. More importantly, I learned how to move beyond the visible symptoms of a problem and investigate its underlying technical causes.

### My Biggest Takeaway

Image stitching is not simply about connecting multiple screenshots. It is about ensuring that the correct pixels appear in the correct positions while preventing duplicated, missing, or obscured content.

Effective debugging is not about repeatedly modifying the element where a problem appears. It is about understanding how the entire system works and identifying the root cause of the issue.
