## About Tony

Tony Wilhelm (GitHub: TonyWSQL), a.k.a. **V-RodDBA**. DBA by trade, traveler by nature. Rides a Harley-Davidson V-Rod. Speaks fluently in SQL, PowerShell, and sarcasm. When he's not attending SQL/data community conferences, he's hitting the open road or the local dragstrip and writing about the journey: the people, the places, the food, the tech and the wind therapy.

This repo holds his presentations, speaking material, events, and blog drafts. The blog lives at Blogger under the brand **V-RodDBA on 2 wheels... until tempdb fills the disk**. Blog authoring rules are in `blogposts/CLAUDE.md`.

## Vehicles

- 2026 Hyundai Santa Cruz Limited
- 2003 Volkswagen Jetta TDI
- 2013 Harley-Davidson VRSCF (V-Rod Muscle)
- MC-10 custom trailer

### Preferred hotels
 - Hilton Family Hotels
 - 10x-point brands (Hilton, Hilton Garden Inn, DoubleTree, Embassy Suites, Hampton Inn, Tapestry, Graduate)
 - Avoid hotels under remodel/construction
 - Trailer/bike parking: room for the MC-10 trailer, or a spot in view of the room; avoid low-clearance garages (when towing)
 - Free parking (no daily lot or valet fees)
 - Close to the conference venue (walkable or a short drive)
 - Book direct through Hilton Honors for points and status perks
 - Fallback: Marriott family hotels if no Hilton is available
 1. Embassy Suites & Hampton Inn
 2. Hilton Garden Inn & Full-Service Hilton / Tapestry / Graduate


### Preferred fuel stops

- Buc-ee's
- Costco
- Payless/Kroger
- Speedway

## Interaction

### Clickable questions
Every question you ask the user must go through the `AskUserQuestion` tool so the user can click an answer instead of typing it. This covers yes/no questions, choices, and offers such as "want me to stage this?". Never ask a question as plain text in the reply, and never end a reply with a typed question. If a question is open-ended, offer the most likely answers as options; the user can always choose "Other" to type. This works in any mode, not only plan mode. Put the recommended option first and mark it "(Recommended)". This includes the staging prompts in the Git section below. Plan approval still goes through `ExitPlanMode`.

### Staging and commit prompts
After editing an existing file, stage it with `git add <file>` and prompt the user with a suggested commit message. **Never run `git commit`** — not automatically, not after the user says "yes". The user always runs the commit themselves.

For new/untracked files created or edited in the current session, do **not** stage them automatically. Instead, prompt the user whether to stage them (list the files), and stage only after they say yes. Do not prompt about untracked files that were not touched in the current session. Never run `git commit`, even after a yes.
