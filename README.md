# Aryan Sajiv

Computer Science student at the University of Manchester. I build full-stack and AI apps, then test and measure them.

**Looking for a 2027 software or AI internship or placement.**

[Portfolio](https://aryansajiv.vercel.app) · [LinkedIn](https://www.linkedin.com/in/aryan-sajiv/) · [Email](mailto:aryansajiv2@gmail.com)

## Selected projects

### [Tax Point](https://github.com/aryansajiv19/tax-point)

<a href="https://tax-point.vercel.app"><img src="https://raw.githubusercontent.com/aryansajiv19/tax-point/main/docs/ask.png" alt="Tax Point answering a UK tax question with numbered citations to ITEPA 2003" width="640"></a>

Answers UK employment-tax questions only from the text of ITEPA 2003, cites the subsection behind every claim, and says "no answer found" when the Act doesn't cover it.

- **Finding the right law:** vector search alone put the right subsection in the top 5 for 76 of 94 test questions. Adding keyword search and a reranker made it 86, with 27 of 30 on held-out questions. CI fails if it drops.
- **Trusting the answer:** uncited answers are refused. On the first 73-question set, before the reranker, a separate Claude grader marked the research agent correct on 63 of 64 and wrong on none, and it refused all 9 out-of-scope questions.

Python, Claude, BM25, ONNX embeddings, MCP, GitHub Actions, Vercel · [Live demo](https://tax-point.vercel.app) · [Demo film](https://aryansajiv.vercel.app/videos/tax-point.mp4)

### [Tip of the Tongue](https://github.com/aryansajiv19/Tip-of-the-Tongue)

<a href="https://github.com/aryansajiv19/Tip-of-the-Tongue"><img src="https://raw.githubusercontent.com/aryansajiv19/Tip-of-the-Tongue/main/docs/assets/demo.gif" alt="Tip of the Tongue overlay offering the word a speaker stalled on" width="640"></a>

A desktop app that listens on calls, notices when you lose a word mid-sentence, and shows it in a small overlay.

- **Fast enough to help:** the model call starts 0.3 s into a pause and is cancelled if you carry on, so the word appears about 1.5 s after you stop.
- **Quiet when you're fine:** 0 to 1 pop-ups across 165 fluent lines, and the right word on 94% (17 of 18) of stalls in held-out scripted conversations. Not yet tested with outside users.

TypeScript, Fastify, WebSockets, React, Electron, Deepgram, Claude Haiku · [Download for Mac](https://github.com/aryansajiv19/Tip-of-the-Tongue/releases/latest)

### [Dealt](https://github.com/aryansajiv19/plan-ind)

<a href="https://plan-ind.vercel.app"><img src="https://raw.githubusercontent.com/aryansajiv19/plan-ind/main/docs/media/flow.gif" alt="Dealt group voting through elimination rounds" width="640"></a>

Helps friend groups in Dubai agree where to go: the host sets the budget, distance and kind of outing, the app deals nine places, and everyone votes live.

- **One vote each:** ballots go through a database function, so votes sent at the same moment still count once. In a local load test of 200 simultaneous votes, 99% finished in under 250 ms.
- **Safe imports:** links people paste are checked so the server can't be tricked into reaching private addresses.

Next.js, React, TypeScript, Supabase, OpenAI · [Live app](https://plan-ind.vercel.app) · [Demo without an account](https://plan-ind.vercel.app/demo)

### [SkillVerse](https://github.com/aryansajiv19/SkillVerse)

<a href="https://skillverse-sable.vercel.app"><img src="https://raw.githubusercontent.com/aryansajiv19/SkillVerse/main/docs/media/constellations.jpg" alt="SkillVerse skill graph with completed learning paths" width="640"></a>

Maps a software career as a star chart and shows what to learn next. Started at MLH GreatUniHack 2025, where our team of four placed 2nd of 50+; the backend, server-side grading and tests came afterwards.

- **Rankings that keep up:** replacing a per-row count with one window function cut a leaderboard query from 5.4 s to 3.4 ms at 10,000 test players.
- **Grading on the server:** quizzes are graded in the database, and CI fails if the answer key ends up in the client bundle.

React, TypeScript, Supabase, Playwright, pgTAP · [Live demo](https://skillverse-sable.vercel.app)

### Earlier work

- [ASCEND](https://github.com/aryansajiv19/ASCEND): a training app with per-muscle recovery scores and an AI coach.
- [MU0 Memory Game](https://github.com/aryansajiv19/MU0-memory-game): a game in assembly for an eight-instruction processor.
- [Automobile Management System](https://github.com/aryansajiv19/Automobile-Management-System): a Grade 12 dealership records tool in Python and MySQL.
