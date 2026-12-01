# Day 13 - 06/07/2026

**Topic:** Stage-specific prompt engineering

**Work done:**
- Wrote a separate system prompt for each stage of the expedition.
- Made Discovery ask sharp, non-obvious questions about constraints instead of generic ones.
- Limited the number of questions per turn so the user is not overwhelmed.

**What I learned:** Good prompts specify role, output format and what NOT to do.

**Challenge and solution:** The model gave advice too early. Fixed by explicitly forbidding advice before the Analysis stage.

