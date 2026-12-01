# Day 15 - 10/07/2026

**Topic:** Fact extractor design

**Work done:**
- Designed the fact extractor that pulls key details (budget, timeline, skills, constraints) from each user message.
- Defined a JSON schema for facts and wrote the extraction prompt.
- Tested extraction on sample messages.

**What I learned:** Turning free text into structured data using an LLM.

**Challenge and solution:** The model invented facts the user never stated. Fixed by instructing it to extract only what is explicitly said.

