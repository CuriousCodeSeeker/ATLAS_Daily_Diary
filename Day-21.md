# Day 21 - 20/07/2026

**Topic:** Persistent chat history

**Work done:**
- Loaded previous sessions and messages from SQLite on page load.
- Added a way to start a new expedition or continue an old one.
- Tested resuming a conversation after restarting the server.

**What I learned:** Syncing frontend state with backend data.

**Challenge and solution:** Duplicate messages after reload. Fixed by clearing the chat container before rendering history.

