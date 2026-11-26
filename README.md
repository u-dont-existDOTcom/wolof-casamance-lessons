# Wolof · Casamance — lesson browser

A mobile-friendly, static Wolof learning website based on the numbered lesson sequence in the owner's ChatGPT conversation.

## Start here
- Website (GitHub Pages): https://u-dont-existdotcom.github.io/wolof-casamance-lessons/
- Source: `index.html` (all content, CSS and JavaScript in one file; no build dependency).
- First-time default: Lesson **70**, because the learner said they likely stopped there.
- 101 lesson entries are available, with search, topic filters, next/previous navigation, short phrase study, word notes, realism notes, and hidden-answer quizzes.
- The user can mark lessons complete, mark quiz answers for review, and write notes. All personal progress stays in browser localStorage. Export/import supports moving devices.

## Provenance and limits
The entries are **compact study reconstructions**, NOT verbatim archival copies of the original messages. The historical lesson thread contained some contradictory or locally disputed grammar and price examples, so do not treat every phrase as independently verified. No server stores quiz results or personal data.

The learner wants respectful, slower Ziguinchor/Casamance-oriented Wolof, not Dakar Urban slang. French-influenced practical spellings are preferred: **meun, gnew, beugg, marse, keur, diam, tey**. A locally consulted speaker described **su la neexee** as ordinary conversational “please”; **bu la neexee** is more careful/formal in her usage. Avoid automatically replacing **bul ci def** with **bu ci def**; this was a repeatedly disputed correction. Use direct local evidence when making claims about Ziguinchor register. Exact spoken forms differ by speaker.

## Development and maintenance
To revise a lesson, edit the embedded `LESSONS` data in `index.html` or rebuild from the original local source files if available. Preserve numbering and do not overwrite user progress keys. Static, offline-friendly website: no external scripts, fonts, calls, authentication, analytics, or cookies.

## QA completed
- Data count: 101 lessons; no missing or duplicate lesson numbers.
- JavaScript syntax checked with Node.
- Browser tested at 1200px desktop and 390px mobile: lesson 70 initial state, quiz answer initially hidden, reveal, grade, mark complete, select lesson 71, previous navigation; no JavaScript page exceptions.
- Browser persistence uses localStorage with no network.

## Next worthwhile improvements
1. Replace compact summaries with full, verbatim original lesson texts **only after acquiring an authorized, lossless conversation export**. Do not claim the current version has exact originals.
2. Add community-verified local Ziguinchor language feedback and grammatical fixes, with source notes.
3. Optionally sync progress across devices if explicitly requested; do not add a backend solely for study navigation.

## One-line resume
Continue the Wolof lesson browser: inspect `index.html` here, preserve lesson 70 default and hidden-answer quizzes, and use verified Ziguinchor/Casamance usage to correct the compact lesson texts without changing the user's French-influenced spelling preferences.
