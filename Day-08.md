# Day 8 - 30/06/2026

**Topic:** Gemini integration and token streaming

**Work done:**
- Connected to the Google Gemini API and sent the first test prompt.
- Implemented token streaming so the answer appears word by word instead of after a long wait.
- Exposed a /chat endpoint that streams the model output to the client.

**What I learned:** How streaming responses work in Flask using generators.

**Challenge and solution:** The stream was buffered by the browser. Fixed with correct response headers and reading the stream chunk by chunk.


