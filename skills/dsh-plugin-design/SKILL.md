---
name: dsh-plugin-design
description: Build, change, or review the UI of a DeepSeek Harness (DSH) Web plugin so it behaves like native DSH controls such as Full access and Select model. Use for any DSH composer chip, menu, confirmation, dock report, or plugin UI review. Covers source-verified geometry, tokens, keyboard and pointer contracts, and the shared primary-card + finish-rail action menu; it is not a visual theme.
---

# DSH plugin design

DSH plugin UI is part of the DSH UI. Native is a behavior contract before it is pixels: a seat the host already allocated, a 28px composer chip, the host menu surface, the same keyboard model, state next to the action, and localized copy.

Read what the task needs:

- Scope, "what native means", and the document map: `references/overview.md`
- Principles: `references/principles.md`
- Geometry, surface tokens, typography and focus: `references/tokens.md`
- Chip, menu, confirmation, dock report, pending and error: `references/patterns.md`
- The shared composer action contract: always-lit entries, returning to the conversation, success feedback, and localized prompts: `references/composer-actions.md`
- Full access and Select model, the two native references: `references/native-case-studies.md`
- The rules every plugin UI must pass: `references/rules.md`
- Why the source can split while DSH loads one `client.js`: `references/source-layout.md`
- Before you call it done: `references/review-checklist.md`

## Minimum contract

- Register in the host slot. Overlays portal to `document.body`; nothing else appends to it.
- Composer chips are 28px high, 13px / 20px, weight 500, 16px icon, 4px gap, `--dsw-radius-sm`, no permanent fill. Collapse the label at the host's 460px container query and keep the full `aria-label`. Keep the entry present and undimmed in empty sessions and empty drafts; a click with nothing to act on is a silent no-op.
- Panels use `--dsw-elevation-prominent`, `--dsw-menu-surface-fill` and `--dsw-menu-backdrop-filter`; fixed, `z-index: 1100`, 12px viewport inset. Measure, do not guess the side.
- Close on outside `pointerdown`, Escape, or selection. Escape returns focus to the trigger. Never close on blur or focusout.
- Menus use `role="menu"` / `menuitem`; arrow keys move, Enter or Space activates. Native Menu makes Tab activate the focused row and Shift+Tab close; Tab from the trigger enters the list. Default menu rows and finish-rail rows use the hover fill as focus indication; a primary card uses the inset focus ring from `references/tokens.md`.
- A menu with one clear primary path and peer finishing actions may use the split action menu: a brand-filled primary card on the left and an equal finish rail on the right in the same host menu surface. It keeps the same `menu` / `menuitem` semantics and keyboard, pointer, and busy rules; its exact geometry is in `references/patterns.md` and `references/tokens.md`. The compact row menu remains the default.
- One action submits once: a pending lock (plus a 600ms cooldown where a double click could send a prompt twice), `aria-busy`, and disabled options while in flight. The panel stays open with a visible `role="status"` line; the entry keeps its label and geometry. While in flight, Escape, outside `pointerdown`, a second trigger press, Tab, and Shift+Tab do not close it. Close and restore focus after success; failure stays where the user can retry. A model reply is the feedback for prompt sends; use a dock report only for a result with no natural reply.
- An explicit menu item, time choice, or model choice is already the decision: apply it directly. Add a confirmation for permission changes, irreversible acts, or an immediately-sending trigger. Opening a confirmation sends nothing; only its primary action does.
- Colors only from `--dsw-alias-*`; UI copy and every fixed prompt sent to the model come from `ctx.locale` in `zh` and `en`; never import another Harness Client package.
- Send through `session.prompt(..., 'queue')`; create scheduled work through the official schedule Remote. Never change the composer draft unless the action owns that change.
