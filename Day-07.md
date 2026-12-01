# Day 7 - 29/06/2026

**Topic:** Database design with SQLite

**Work done:**
- Designed tables for sessions, messages, extracted facts and conversation state.
- Wrote helper functions to create a session, save a message and load history.
- Tested inserts and reads with sample data.

**What I learned:** Designing tables so that a conversation can be resumed later.

**Challenge and solution:** 'Database is locked' errors on repeated writes. Fixed by using short-lived connections and closing them after each operation.

