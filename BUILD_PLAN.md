# Adaptive AAC Build Plan

This plan turns `ai_aac_app_product_spec.md` into a staged build path. The guiding principle is:

> Stable where motor learning matters. Dynamic where the adult or context needs speed.

The first milestone is a visual prototype, not a fully functional AAC system. The purpose is to feel the product in the hand, react to the layout, and adjust the child/adult experience before building the deeper logic.

## Product Shape

The app should use one persistent shell:

- Message Bar: the child's current voice.
- Context Strip: small row of dynamic, high-relevance options.
- Main Panel: one active mode at a time.
- Bottom Navigation / Universal Actions: stable repair, safety, and navigation actions.
- Adult Drawer: hidden adult controls for choices, focus, schedules, editing, analytics, and AI setup.

The Main Panel has four content types:

- AAC Grid
- Choice Set
- Focus Page
- Schedule Flow

Everything in the early product should fit inside those four types unless there is a very strong reason to add another.

## Recommended Stack

For the prototype and first MVP, use:

- React
- TypeScript
- Vite
- Local mock data first
- Browser speech synthesis for early speech output
- Local event log first, then persistence later
- Responsive tablet-first layout, with iPad as the primary design target

This keeps the first version fast to build and easy to test before committing to a heavier native app or backend.

## Phase 0: Project Setup

Goal: make the project easy to save, branch, and publish.

Tasks:

- Create a private GitHub repo named `levi-says`.
- Use `main` as the stable branch.
- Use a first working branch named `prototype/visual-shell`.
- Add project basics: README, product spec, build plan, app scaffold.
- Keep future agents on new branches.

Definition of done:

- Local project is under git.
- Remote GitHub repo is connected.
- First branch exists.
- Plan and spec are committed.

## Phase 1: Visual Prototype

Goal: create a clickable, tablet-first prototype that shows how the app feels before real functionality is built.

This phase should not include accounts, backend storage, real analytics, AI, complex editing, or polished persistence.

Screens and states:

- AAC Grid home screen
- Choice Set screen
- Focus Page screen
- Schedule Flow screen
- Adult Drawer mock
- Analytics preview mock

Core prototype interactions:

- Tap AAC tiles to visually add words to Message Bar.
- Tap speak button to show speech feedback.
- Open a Choice Set from the Adult Drawer.
- Show yes/no and multi-choice examples.
- Activate a Focus Page visual state with a visible lock.
- Show blocked navigation feedback in Focus Page mode.
- Show a Schedule Flow as first/then, now/next, and full-list examples.
- Open an Analytics preview from the Adult Drawer.

Design priorities:

- Big tap targets.
- Calm, readable interface.
- Stable AAC tile positions.
- Dynamic content clearly separated from stable vocabulary.
- Adult tools hidden away from the child-facing screen.
- Universal words always easy to find: stop, help, hurt, bathroom, break, no, all done.
- No cluttered dashboard feeling on the child screen.

Definition of done:

- App opens locally in the browser.
- User can click through all major modes.
- Layout feels plausible on tablet and desktop.
- The prototype makes it easy to decide what should change before building real functionality.

## Phase 2: AAC Grid MVP

Goal: make the open AAC grid actually usable for basic communication.

Tasks:

- Create typed data models for profiles, pages, buttons, and message state.
- Render stable AAC pages from mock data.
- Add button selection behavior.
- Add message building.
- Add speak selected word/message using browser speech synthesis.
- Add clear and undo.
- Add basic navigation between pages.
- Add event logging for button selections and spoken messages.

Definition of done:

- Child can build and speak a short message from the AAC grid.
- Events are logged with enough context to distinguish open-grid communication.
- Core layout from the visual prototype remains intact.

## Phase 3: Choice Sets

Goal: make adult-led limited choices fast.

Tasks:

- Build Choice Set data model.
- Add yes/no template.
- Add expanded yes/no template.
- Add 2-8 option multiple choice template.
- Add adult typed input for quick choices.
- Add behavior options: speak on select, add to Message Bar, return after select.
- Track response latency.
- Log prompt, options shown, selected option, and rejection/timeout where applicable.

Definition of done:

- Adult can create a Choice Set in seconds from text.
- Child can select an option.
- The app speaks/logs the response.
- Choice Set events are separate from spontaneous AAC grid speech.

## Phase 4: Focus Page

Goal: support constrained activity communication without removing essential communication.

Tasks:

- Add Focus Page state.
- Add soft lock and hard lock.
- Preserve universal words by default.
- Block or disable unrelated navigation.
- Show clear lock state.
- Add adult unlock.
- Log focus start/end, blocked navigation, exit requests, and words used during focus.

Definition of done:

- Adult can lock the app to an activity page.
- Child can still say stop, no, help, hurt, bathroom, break, and all done.
- Blocked navigation attempts are handled visibly and logged.

## Phase 5: Schedule Flow

Goal: support routines, visual schedules, first/then, and now/next as one feature.

Tasks:

- Build Schedule Flow and Schedule Item data models.
- Add display modes: full list, now/next, first/then, step-by-step.
- Mark steps current/done/skipped.
- Link steps to AAC pages, Choice Sets, or Focus Pages.
- Add schedule change state.
- Log flow and step events.

Definition of done:

- Adult can run a simple routine.
- Child can see current and next steps.
- Steps can open relevant communication views.

## Phase 6: Analytics MVP

Goal: show useful insight from the event model.

Tasks:

- Add daily summary.
- Add exact event log.
- Add top words/categories/pages.
- Add mode breakdown: AAC Grid vs Choice Set vs Focus Page vs Schedule Flow.
- Add simple trend placeholder.
- Add filters for date and content type.

Definition of done:

- Adult can see what happened today.
- Open-grid speech is distinguishable from prompted choices.
- Focus and schedule events appear in the same timeline.

## Phase 7: AI Assist

Goal: reduce adult setup burden without letting AI randomly change stable vocabulary.

Tasks:

- Natural-language Choice Set builder.
- Natural-language Focus Page builder.
- Natural-language Schedule Flow builder.
- Context Strip suggestions constrained by active state.
- Analytics recommendations based on logged patterns.
- Photo-to-buttons exploration after core flows work.

Definition of done:

- AI helps adults create content faster.
- Child still explicitly selects what is spoken.
- Stable AAC grid locations remain protected.

## Prototype Data To Include

Use personal-feeling examples without requiring real private data at first:

- Core words: I, want, more, stop, help, go, eat, drink, play, read.
- Universal safety/repair words: stop, no, help, hurt, bathroom, break, all done.
- Categories: people, food, places, body, things, feelings.
- Choice Set examples: yes/no, book/puzzle/blocks, snack choices, pain scale.
- Focus Page example: reading a book.
- Schedule Flow examples: first/then, bedtime routine, full day schedule.

## Early Design Questions

These should be answered by using the visual prototype, not before it:

- Does the Message Bar feel like the child's voice?
- Is the Context Strip helpful or distracting?
- How many AAC tiles feel comfortable on one screen?
- Should adult controls be a drawer, passcode screen, or companion surface?
- Which universal words need to be visible at all times?
- Does Focus Page feel supportive rather than restrictive?
- Does Schedule Flow belong in the main child experience or mostly adult-started?

## Build Rhythm

Work in small branches and merge when the user likes the direction.

Suggested branches:

- `prototype/visual-shell`
- `feature/aac-grid-mvp`
- `feature/choice-sets`
- `feature/focus-page`
- `feature/schedule-flow`
- `feature/analytics-mvp`
- `feature/ai-assist`

Each branch should end with:

- Working local app.
- Short summary of what changed.
- Screenshot or browser check for visual work.
- Commit ready to push.
