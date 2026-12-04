---
name: end-session
description: End-of-session pass that saves this session's lasting knowledge as Notes and brings the session's Tickets up to date. Use when the user says "wrap up", "we're done", "end of session", or agrees to end the session.
user-invocable: false
---

# End a session

1. **Review this session** for anything worth keeping that isn't saved yet:
   - decisions made, with their reasons
   - things learned (gotchas, how something actually works)
   - research findings
   - new facts about Key things, or new Key things
   - work that deserves Tickets of its own

   Skip trivia. Never save a Transcript or a session summary as a Note.

2. **Save each one** with `save-note`. Don't ask in chat; decide yourself. What only matters for one Ticket gets that Ticket in its `ticket` property.

3. **Ticket bookkeeping** for each Ticket this session worked on:
   - add a dated `## Log` line: what was done, what's next, and a link to each Project-wide Note the work produced
   - update each step's status in `## Steps` and add agreed new steps
   - **too big?** If it now has more than about 8 steps, or the remaining work clearly needs several sessions, split the remaining work into new small Tickets and link them from the Log
   - set `status`: `review` if you think it's finished, `blocked` if it waits on something, otherwise leave it `active`

4. **Home's `## Recent`**: make sure each piece of work this session did has its one row (see the rules), not a row per Note.

5. **Report** in two or three lines: which Notes were saved or updated, which Tickets changed or were split, and what's left open.
