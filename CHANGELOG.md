# Change log

## 2026-12-17 — Unified ink buddy style

- Restyled the non-unicorn buddies as transparent monochrome ink drawings with cream paper fills, dark contour lines, and sketch details to match the Star unicorn artwork.
- Applied the same full-body treatment in both the buddy chooser and the growing garden.

## 2026-12-17 — Buddy art visibility repair

- Rebuilt the non-unicorn buddy illustrations with dependable inline SVG shapes and solid color fills.
- Restored visible artwork for fox, dragon, cat, owl, panda, turtle, and shark in the chooser and after hatching.
- Kept the unicorn as the transparent full-body Wikimedia illustration.

## 2026-12-10 — Client-facing cleanup and transparent buddy art

- Kept onboarding copy visitor-facing and removed the client-specific name from the visible setup experience.
- Replaced transaction, settings, and add/spend controls that used text symbols with crisp inline SVG icons.
- Removed the colored image-box treatment from the internet-sourced unicorn so the line drawing blends into the garden scene; the artwork remains a real Wikimedia Commons image.
- Added sizing rules so buddy art and activity icons stay sharp and aligned at every stage.

## 2026-12-10 — Initial Pocketful build

- Created a responsive, static HTML/CSS/JavaScript budget tracker for Sophie’s use case.
- Added two-step onboarding for a goal name, target amount, deadline, and a visual savings buddy.
- Added income and spending entries with names, amounts, dates, history, and running balance.
- Added visual-metaphor growth states (egg → hatchling → growing buddy → fully grown) and progress bar.
- Added localStorage persistence for goals, buddy selection, and transaction history.
- Added “start over,” edit goal, modal transaction forms, empty state, toasts, accessible labels, and mobile layout.
- Planned browser smoke test: create goal, add money, log spending, refresh, and verify persistence.

### Browser smoke test

- Created a “Pokemon booster box” goal for $60 with a deadline and Sunny fox buddy.
- Added “Chores this week” for $10: dashboard updated to 17% and showed the fox stage.
- Logged “Slushie” for $3.50: balance recalculated to $6.50, progress to 11%, and history showed both entries.
- Refreshed the page: goal, balance, growth state, and both history entries persisted from localStorage.

## 2026-12-10 — Buddy detail polish

- Faded onboarding examples and prefixed them with “e.g.” so placeholders read as hints, not entered values.
- Fixed buddy rendering so the selected species is used consistently (including Comet dragon).
- Replaced emoji-only dashboard art with detailed inline SVG fox and dragon models, including heads, bodies, legs, tails, wings, horns, and faces.
- Added egg, baby, growing, and full-size visual scale stages.
- Preserved existing transaction history when editing a goal or switching buddies.

### Follow-up browser test

- Opened Edit goal, selected Comet dragon, and saved without losing the existing three activity entries.
- Added $20 in extra chores to move the buddy to 44%; the dashboard visibly showed the detailed dragon model and Comet greeting.

## 2026-12-10 — Dashboard controls and settings

- Replaced “Big kid energy” with “Almost grown.”
- Replaced generic plus/minus history marks with contextual icons (chores, gifts, money, drinks, games, and shopping).
- Moved the reset action from the header to a clearly labeled “Reset garden” control in the footer.
- Added a functional Settings panel with check-in frequency, buddy sparkle visibility, reduced motion, local-only storage messaging, and an edit-goal shortcut.
- Verified the settings panel saves preferences and removes decorative sparkles when disabled.
- Improved the settings switches with visible tracks, contrasting thumbs, checked-state color, and left/right motion; verified visually in the browser.

## 2026-12-10 — Image-backed buddy roster

- Replaced the hand-built animal models in the picker/garden with image-backed buddy art.
- Expanded the roster from three to eight choices: fox, dragon, cat, owl, panda, turtle, unicorn, and shark.
- Kept the selected buddy synchronized between the picker, greeting, and growth garden image.
- Verified the expanded image picker in the browser with Comet dragon selected.

## 2026-12-10 — Personalized setup controls

- Removed the pre-selected Sunny fox state; new users must intentionally choose a buddy, with a clear prompt if they continue without one.
- Expanded settings with buddy nickname, weekly chore amount, garden mood themes, check-in cadence, sparkle visibility, reduced motion, and edit-goal access.
- Weekly chore amount now pre-fills future add-money entries, nickname updates the greeting, and theme choices apply across the garden.

## 2026-12-10 — Custom liquid-glass art direction

- Replaced remote buddy image assets with native inline SVG artwork.
- Added a shared minimalist geometric/liquid-glass visual system with mint → lavender → peach gradients, translucent highlights, crisp silhouettes, and soft glass shadows.
- Applied species-specific silhouettes for all eight buddies in both the picker and growth garden.

## 2026-12-10 — Cleaner first journey

- Added a required name question at the beginning of onboarding and use it in the dashboard greeting.
- Reset garden now clears all onboarding fields and buddy selections before returning to the welcome screen.
- Removed the meaningless three-dot goal menu and replaced it with a clear Edit button.
- Browser check confirmed the edit form now starts with a personal name field and the goal card exposes “Edit goal details” instead of an unexplained menu icon.

## 2026-12-10 — First-visit welcome refresh

- Replaced the pre-goal welcome copy with a clearer “Raise a dream. Watch it grow.” journey introduction.
- Hid settings and reset controls until a goal exists, so the first screen only presents relevant next steps.
- Replaced the single right-side egg with a liquid-glass constellation showing all eight creatures users can raise.
- Replaced the Pocketful star mark with an ankh symbol representing life and renewal.

## 2026-12-10 — Loss aversion and unicorn recovery

- Added a spending warning before an expense is saved when it will lower the buddy’s balance; users can keep their progress or continue honestly.
- Made the buddy visibly shrink through lower progress stages after confirmed spending.
- Replaced the browser-confirm reset flow with a dedicated warning modal explaining that the goal, history, and growth will be lost.
- Added a second confirmation action and a safe “Keep my buddy” exit.
- Replaced the previously invisible unicorn fallback with an internet-sourced unicorn line illustration and contrast treatment so it renders visibly in the garden.
- Verified both warning modals and confirmed a $5 spend reduced progress from 50% to 38%.
