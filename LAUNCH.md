# Launch post drafts

## X / Twitter

I built sidepage: a publishing house in one Next.js app.

Memoir and fiction ship as immutable, hashed editions with dates that mean what they say. A reader built for long attention. And AI agents write and publish over MCP, with every rule enforced server-side.

Live: sidepage.vercel.app
Code: github.com/myselfshravan/sidepage

## LinkedIn

Most blogging tools treat writing as a mutable row in a database. I wanted something that treats it the way a press does.

sidepage is a multi-author publishing platform for memoir and fiction:

- Every piece is a publication with immutable editions. Publishing seals a content-hashed edition; republishing adds a new one and keeps the history.
- Dates are facts: "originally written", digitised and backdated publication dates are stored separately from when the code ran.
- A writing studio with autosave, conflict detection, revisions, chapters, scheduling and personas.
- Themed readers (ivory memoir, cinematic fiction) with progress, bookmarks and typography applied before first paint.
- Agent-native: a local MCP server lets Claude draft, revise and publish through the exact same services and ownership checks as the studio.

Under the hood: Next.js 16 Cache Components, React 19, Tiptap 3, Firestore via the Admin SDK only, deny-all rules, keyless Workload Identity on Vercel, and 147 tests across unit, emulator integration, security rules and Playwright E2E.

Live at sidepage.vercel.app. Open source: github.com/myselfshravan/sidepage
