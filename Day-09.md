# Day 9 - 31/06/2026

**Topic:** Basic chat interface

**Work done:**
- Built the HTML and custom CSS chat layout using vanilla JavaScript, following the paper sketches from Week 1.
- Connected the input box to /chat and rendered streamed text live.
- Added marked.js to render Markdown replies (lists, bold, headings).

**What I learned:** Using the Fetch API with a streaming reader and rendering Markdown.

**Challenge and solution:** Markdown flickered while streaming. Fixed by re-rendering from the accumulated text on each chunk.

