# Study Plan Builder

An interactive planner for the MSc Data Science at Sapienza (2026/27 enrollment).
Drag courses between the four semesters and the pool of electives; the page totals
ECTS per semester and checks each requirement group (Required 39, A 6, B 18, C 6,
D 12, free choice 12, AAF 3, thesis 24) against the 120 ECTS target.

- Mouse: drag any card. Phone or tablet: drag by the dotted grip, or tap a card and pick where to move it.
- The current layout is kept in the link (`#plan-...`), so **Copy share link** gives others your exact plan.
- **Add a course not listed** (under Other courses) adds any course, e.g. a free choice from another programme. Added courses travel in the share link too.
- **Saved plans** keeps named versions (e.g. "Option B with NLP") in the browser; each has Open, Copy link and Delete.
- **Copy as text** gives a plain list per semester for email or the submission form.

## Run it

It's one static file with no build step. Open `index.html` in a browser, or publish with
GitHub Pages (Settings > Pages > Deploy from branch > `main` / root).

## Editing courses

Course data is the `COURSES` array near the top of the script. Each course's two-letter
`k` is used in share links, so don't change existing keys. Your default plan is `MY_PLAN`.
Details marked "Not checked" were not confirmed against the 2026/27 catalogue. `CHECKED` holds the date the list was last compared with the catalogue; it is shown in the info note.

## Comments

Students leave comments on a course with "Comment on this course" in its details, or with the Comment button. Anyone who has Commenter access can read and add comments.

Free-choice courses have a `from` field naming the master's programme they belong to, and it is shown on the card.
