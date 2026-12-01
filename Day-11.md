# Day 11 - 04/07/2026

**Topic:** State persistence and transitions

**Work done:**
- Coded the state machine and connected it to the SQLite state table.
- Saved the current stage after every message so a session can be resumed after a restart.
- Wrote simple tests for each transition.

**What I learned:** Persisting state in a database instead of memory.

**Challenge and solution:** State sometimes advanced twice for one message. Fixed by updating state only once per request.

