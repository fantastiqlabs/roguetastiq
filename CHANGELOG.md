# Changelog

## 0.0.15 — 2026-12-11

- The feedback settings now offer a selectable repository URL.
- The optional city and inn visibility setting now updates when the player enters or leaves a resting area.

## 0.0.14 — 2026-11-28

### Fixed

- Refresh world-map marker providers through Blizzard's secure MapCanvas dispatch, avoiding protected `SetPassThroughButtons()` calls from tainted addon event paths.
- Stop rebuilding world-map pins on minimap zoom changes; the minimap marker ticker already handles those updates.

Live Forever-client verification of map marker refreshes is pending.

## 0.0.13 — 2026-11-24

### Added

- Show the installed addon version in the Addon Settings page, read from the addon's TOC metadata.

## 0.0.12 — 2026-11-23

### Fixed

- Show the reagent shopping popup only at catalogued poison vendors and Shady Dealers with relevant stock. Opt-in auto-buy follows the same check.
- Split large reagent orders at the merchant quantity limit and report remaining materials after checking bags.

### Changed

- Choose poison ranks directly from buttons in the vendor popup.

Live-client verification of vendor purchases is pending.

## 0.0.11 — 2026-11-17

### Fixed

- Deferred application-bar visibility changes until combat ends, avoiding protected `Show()` and `Hide()` calls while secure action buttons are locked down.
- Added a regression check for both visibility directions during combat and after combat.

## 0.0.10 — 2026-11-15

### Added

- Added poison recipe/rank and batch-size selectors to the vendor popup, with updated estimated reagent costs.

## 0.0.9 — 2026-11-15

### Fixed

- Keep the coating bar's dropped screen anchor when saving and restoring its position.

## 0.0.8 — 2026-11-14

### Added

- Added a poison-vendor shopping popup with current vendor stock, bag counts, missing reagent quantities, and estimated cost for the selected recipe and batch size.
- Added a deliberate **Buy required materials** action that buys only available missing reagents. Optional auto-buy on supported vendor open is configurable and off by default.
- Added filterable world-map and minimap markers for Forever-seen Shady Dealers, poison reagent vendors, and Rogue trainers, with nearby world-map NPCs grouped into shared tooltips.
- Added a Stealth/eat food source selector for an exact item name or one of the first 12 action buttons holding the player's preferred food.
- Added configurable Fadeleaf reminders at vendors and the Auction House, plus a low Flash Powder warning with an adjustable threshold.
- Added action-button selectors for dagger and main-hand weapon macro templates while retaining direct item-name inputs.
- Added purchase-plan and merchant-session tests for exact quantities, stock, money, bag capacity, popup configuration, and the opt-in repeat guard.
- Added supply-reminder tests for thresholds, disabled settings, and one-warning-per-low-stock period.
- Added macro tests for item-name and action-button weapon macro generation.

### Safety

- Purchases stop at Blizzard's high-value confirmation threshold and report partial or client-blocked requests. The addon never claims it crafted poison.
- Live client verification remains required for Forever's addon-originated merchant purchase behavior.
- NPC marker placement and minimap rotation still require live client verification against the current Forever build.
- Last-paid Fadeleaf price is not shown because the current client exposes no reliable transaction-history source.

## 0.0.7 — 2026-11-14

### Added

- Added a **Create this macro** action for reviewed templates, with account or character storage, macro-count status, and confirmation before replacing a same-scope macro. Creating a macro never executes it.
- Added the selected racial to the visible dropdown label and the Burst macro preview.

### Fixed

- Saved the coating bar position relative to the screen center after dragging, so it restores to the same place after reload without requiring the bar to be locked.
- Narrowed the multiline macro preview to fit within the options panel.

## 0.0.6 — 2026-11-14

- Replaced the macro input skin with a bordered multiline preview so complete templates are visible.
- Added short explanations for the template selector, laugh toggle, racial and food fields, and copy action.

## 0.0.5 — 2026-11-14

- Added selectable opposing-player alert sounds and Cheer, Laugh, and Roar emotes, with a preview button.
- Removed the dropdown suffix that looked like a poison or stone rank.
- Kept option labels ASCII-only so the Forever client font does not show replacement glyphs.
- Emote choices perform the selected character emote; raid warning remains the default.

## 0.0.4 — 2026-11-14

- Increased the macro preview area so longer templates are readable.
- Made the repository URL visible in the contact section and added a chat reminder button.
- Separated poison and stone labels into fixed columns and widened the bar to prevent overlap at all size presets.
- Split options into QOL, Macros, Addon Settings, and PvP tabs, with shorter controls inside the panel.
- Replaced non-ASCII punctuation in in-game labels to avoid missing-glyph boxes in the legacy client font.
- Added an optional setting to hide the coating bar in cities and inns.

## 0.0.3 — 2026-11-14

- Added configurable bar lock, saved drag placement, and small/standard/large size presets.
- Changed coating selectors to dropdown menus and narrowed settings controls.
- Added a poison recipe planner that compares required materials with bag counts.
- Added configurable macro previews for stealth, Sap, attack starts, weapon swaps, dagger openers, and cooldowns, with food/racial placeholders and optional laughs.
- Added configurable opponent-player sound alerts by world, battleground, or instance context.
- Added in-game mail feedback details and a copyable repository link.
- Added a Discord announcement workflow for published releases.
- Live-client verification is still required for game API behavior and macro results.

## 0.0.2 — 2026-11-14

- Added a combined Main Hand/Off Hand coating bar with separate poison and stone icons.
- Added independent poison and stone warning controls and a forced-visibility toggle.
- Added Interface → AddOns settings, a minimap button, and per-hand normal/Shift/Ctrl/Alt coating actions.
- Added bag-aware selection of the highest available rank in a chosen poison family.
- Show remaining time in minutes at one minute or more, then seconds below one minute.
- This release needs a live-client check of click-to-apply behavior.

## 0.0.1 — 2026-11-14

Initial public development preview.

- Added the Main Hand and Off Hand coating indicators.
- Added configurable time and charge warning thresholds.
- Added Forever API research and release/install notes.

The initial preview has not been loaded in the live game client. Client-dependent behavior remains subject to the smoke checks listed in the product documentation.
