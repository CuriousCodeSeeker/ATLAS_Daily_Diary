# Day 16 - 13/07/2026

**Topic:** Persistent memory: never re-ask the same question

**Work done:**
- Saved extracted facts in SQLite, linked to the session.
- Injected known facts into every prompt so ATLAS does not repeat questions.
- Handled updated facts, where a newer answer replaces the old one.

**What I learned:** Memory is about retrieving the right facts at the right time, not just storing them.

**Challenge and solution:** Duplicate facts with slightly different wording. Fixed by normalising keys before saving.

