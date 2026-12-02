# Agri360 · AI in Agri workshop (Brazil, December 2026)

Live workshop tool: facilitator console, 5 team pages and a phone poll, synced through Supabase.

| View | Link |
|---|---|
| Start page with QR codes | `index.html#/` |
| Facilitator console (PIN) | `index.html#/facilitator` |
| Team pages | `index.html#/team/t1` … `#/team/t5` |
| Poll | `index.html#/poll` |

## Set-up
1. Run `supabase/schema.sql` in the Supabase SQL editor.
2. Put the project URL and anon key in the CONFIG block at the top of the script in `index.html` (`SB_URL`, `SB_KEY`). Without them the page runs as an offline demo.
3. Facilitator PIN is set in the same block.
4. Before the session: console → **Reset workshop**. For a rehearsal: **Load demo data**.
