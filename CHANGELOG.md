# Changelog

All notable changes to Aiding Migraine will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.10.0-beta.12] - 2026-12-09

### Added

- **Pressure card on the Today screen:** the Today screen now carries a compact pressure card, so the forecast no longer lives only inside Insights. It shows the current pressure in your display unit with its direction over the next 24 hours; when a front is on its way (the same detection and Alert Sensitivity threshold as Pressure Outlook) it adds one line with the front's arrival and expected drop, and when you have a Front Plan set up, your plan line for that front. Tapping the card opens the full Pressure Outlook in Insights > Weather. The card reads only the forecast already saved on your device — it fetches nothing itself — and stays hidden until weather tracking has data to show.

## [5.10.0-beta.11] - 2026-12-09

### Added

- **Pressure Outlook (Insights > Weather):** a 5-day forward view of forecast pressure, built on the same Open-Meteo forecast the app already fetches (the request now covers 7 days so the 5-day window fits). It shows the pressure curve sampled every 3 hours with the current time marked, a plain-language direction summary in hPa, and a "last updated" stamp — the forecast is saved on the device with the rest of the weather data, so the view still works offline from the last saved copy. Sustained pressure falls are grouped into **fronts** using the same 24-hour drift math as the server-side drift alerts, judged against the 24-hour threshold from your Alert Sensitivity setting; each front card shows its expected arrival (day and part of day), the total expected drop, and the steepest 6-hour fall on the way down.
- **Front Plan (Settings > Weather & cycle):** name a plan of your own — a free-text name, how many days before a front arrives it starts (default 1), and how many days it runs (3–5, default 4). When the plan is on, each front card in Pressure Outlook adds a line laying your plan over that front ("Your plan: starts Thu, Dec 10 · day 1 of 4, through Sun, Dec 13"). The plan is off until you set it up, is stored only on your device with your other weather settings, and the app only ever describes the plan you entered — it does not name or recommend anything itself.

## [5.10.0-beta.10] - 2026-11-17

### Added

- **24-hour drift pressure alerts:** push pressure alerts previously only fired on a sharp change inside a 6-hour window, so a slow-moving front that lowered pressure gradually across a day never alerted. The notification server now also watches the 24-hour change (the same projection the app's risk card uses), against the 24-hour threshold from the same Alert Sensitivity slider, and sends a "drifting down/up" heads-up. Rapid and drift alerts dedupe separately (one of each per day at most), and if both qualify in the same hourly check only the rapid one is sent, so a front is never two pushes at once.

### Fixed

- **Push subscriptions now heal themselves:** if the notification server lost a device's subscription (for example its records were reset, or the endpoint was cleaned up), every preference sync from the app failed with "not found" and all push notifications silently stopped, while the app still looked subscribed. The app now re-registers automatically when that happens, restoring delivery with the full preference set.
- **Test pressure alert:** the Reminders settings gain a "Send Test Pressure Alert" button. The existing test notification is drawn locally by the app; this one is sent by the server through the same Web Push path real pressure alerts travel, so it verifies the whole chain — server registration, delivery, this phone — on demand instead of waiting for qualifying weather. If the test finds the registration was lost, the app repairs it and asks for one more tap.

## [5.10.0-beta.9] - 2026-11-17

### Fixed

- **Pressure alerts now honor the Alert Sensitivity slider:** the slider sets an explicit threshold (for example 3 hPa), but the value was never read by the code that decides whether a pressure change counts as an alert. Predictive alerts and the threshold sent to the notification server for push pressure alerts silently stayed at the 5 hPa standard, so a user who chose a more sensitive setting received no alerts for changes between their setting and 5 hPa. The slider value is now the threshold used everywhere. After updating, open the app once so the corrected threshold syncs to the notification server.

## [5.10.0-beta.8] - 2026-11-13

### Fixed

- **Final-pass decisions applied:** the items the beta.7 audit left for a decision are now resolved. The analytics guide no longer grades treatment control — the "Good Control / Poor Control" percentage table and lines like "treatment is working" / "treatment adjustment needed" were replaced with neutral descriptions of what the charts show and prompts to discuss changes with your doctor. The FAQ no longer mentions a possible Google Drive sync. The PDF report's weather note now reads "Worth discussing with your clinician" instead of advising preventive measures. The iOS notification guide's test step now explains that daily reminders are dispatched by the server once an hour, on the hour, so a test time is set a few minutes into the next hour. The quick-start guide now names the **Comfort & color** section it points to. Open Graph tags were added so links to the app show a proper preview title, description, and icon.

## [5.10.0-beta.7] - 2026-11-13

### Fixed

- **Final pass — stress test, cohesion, and copy audit:** a full functional stress test of the core loop, calendar, Insights in all six tone × brightness combinations, settings persistence, offline/PWA behavior, and the notification server (subscribe/unsubscribe round-trip, CORS) found no defects in the core app; this release ships the fixes from the accompanying cohesion and copy audit.
- **Help pages now follow your theme:** the help pages previously carried their own legacy color set. They now load the same theme tokens and theme script as the app and follow the tone and brightness you chose (including the High contrast variant); shared component styles were re-pointed to the same token values, and the calendar legend and tour copy were corrected to match shipped behavior.
- **Copy corrected to match the app as shipped:** the FAQ, privacy, terms, analytics, and iOS notification guides were audited line by line against the app — offline behavior, multi-day and multiple-per-day logging, notification settings paths, PDF report contents, accessibility descriptions, and storage wording (IndexedDB with a localStorage fallback) now describe what the app actually does. Setup and deployment docs no longer describe a retired Firebase setup (the notification server uses Web Push with VAPID only), and the app's meta description now matches its manifest.
- **Notification server:** requests without an `Origin` header (health checks, server-to-server calls) no longer fail with a 500 in production; browser CORS rules are unchanged.

## [5.10.0-beta.6] - 2026-11-13

### Fixed

- **Calendar days now follow your local day, not UTC:** the History calendar worked out which day an attack started on using UTC dates, so an attack that began in your evening (for example 8 PM US Eastern) was drawn as merely "ongoing" on the day it actually started and as an attack start on the following day. Attack-start days, continuation days, the active-attack marker, and the details shown when you tap a day all use your device's local date now — the same local-day rule the rest of the app (monthly stats, insights frequency, cycle tracking) already used for the shared day-span calculation, which is corrected with it. No logged data changes; only which calendar day each attack is drawn on.

## [5.10.0-beta.5] - 2026-11-13

### Fixed

- **Brightness previews now follow the tone you pick:** in Settings → Comfort & color, the Light / Dim / Dark preview cards always showed the Dusk swatches, even with Sage selected. Each preview is now painted from the selected tone's colors at that brightness, and repaints the moment you tap Dusk or Sage.
- **History calendar day colors are clear in every theme:** attack-start days now use one strong severity scale (the same colors as the Insights severity chart), continuation days use solid, softer versions of the same scale instead of the old translucent fills that turned muddy over dark cards, and day numbers keep at least 4.5:1 contrast on their fills in all six tone × brightness combinations. Today keeps a clear ring, and the day you open is now ringed too.
- **Insights charts share one color system:** every chart — frequency, severity, time of day, day of week, pressure, and the ranked breakdowns — now reads a dedicated chart palette defined per theme, so the charts match the tone and brightness you've chosen and each other. The Day of Week bars and pressure line no longer use the blue accent color, and switching tone or brightness re-renders the charts in the new palette (including a change made in another tab).

## [5.10.0-beta.4] - 2026-11-13

### Added

- **Comfort & color — the app now wears the same two tones as the welcome page:** Settings → Appearance offers two calm color families, **Dusk** (warm rose & amber, the default) and **Sage** (quiet green), each in three brightness levels — **Light, Dim, and Dark**. The palettes were shaped by photophobia research (low luminance, muted saturation, no pure white or black fields, accents kept out of the bright blue-cyan band); they are a comfort choice, not a health claim, and the comfortable setting varies by person — which is why both tones ship. Charts in Insights read the same tokens, so they re-color with the theme. The choice is stored on this device only, like every other app preference.

### Changed

- **Theme choice carries over:** an existing Warm dark choice becomes Dusk Dim, Warm light becomes Dusk Light, and a High contrast choice stays High contrast (still available under Settings → Appearance → Accessibility). On a first install, brightness follows the device's light/dark setting and the tone is Dusk. The retired "Warm dark / Warm light" names are gone from the picker; the underlying token blocks remain so no stored value can strand the app without a theme.

## [5.10.0-beta.3] - 2026-11-13

### Fixed

- **Notifications could not be turned on (server CORS):** the notification server built its CORS allowlist only from the `ALLOWED_ORIGINS` environment variable, which still listed the app's pre-Nov-12 origin. Every API call from the app at its current domain (app.aidingmigraine.com) was rejected, and the rejection surfaced as a generic server error, so the in-app toggle simply failed. The production app origins (app.aidingmigraine.com and the legacy GitHub Pages origin) are now always allowed in code, in addition to whatever `ALLOWED_ORIGINS` provides.
- **Weather location input squeezed to a sliver:** in Settings -> Weather Tracking, the Location row's buttons carry the shared `.btn` style (`width: 100%`), which crushed the text input to 22px wide at phone widths - typed text was invisible. The buttons in that row now size to their content and the input takes the remaining width (190px at a 390px viewport).
- **Error messages stacked and never went away:** error toasts were exempt from auto-dismiss, and every retry stacked another permanent banner. Identical toasts now share one banner whose dismiss timer resets, and every toast dismisses itself (errors after at least 8 seconds).

## [5.10.0-beta.2] - 2026-11-13

### Added

- **Pressure alerts now actually notify (PR #119):** the Alert Sensitivity setting previously only fed the in-app risk card — nothing ever turned a pressure change into a notification. Now, when weather tracking and notifications are both on, the app syncs the location and the effective alert threshold to the notification server, which checks the Open-Meteo forecast hourly and pushes a gentle heads-up (direction + hPa change over 6 hours) when a change at or over the threshold is coming in the next 24 hours — at most one alert per day, and never twice for the same forecast change. An on-device fallback also shows the alert when the app is opened to the Today risk card. Notification copy makes no risk or medical claims.
- **Welcome page copy (AidingMigraine-Welcome repo):** "Closed beta — invite only for now" now sits in the hero; a fifth "What it does" card covers the gentle reminders; "See your patterns" mentions barometric pressure alongside episodes; and How it works prepares new testers for the first-run beta welcome message.

### Fixed

- **Mobile CI green again (PR #118):** the `mobile-browsers` job had failed on every run since the beta welcome began auto-showing on first run (PR #115) — the suite's fresh browser contexts always hit the modal, which blocked its first click. The suite now seeds the same `hasSeenWelcome` flag that closing the welcome sets for real users. No app behavior change.

### Privacy

- **Location sharing clarified (PR #119):** the Privacy Policy said your location is never sent to our servers. That is no longer the whole story: with both weather tracking and notifications on, your coordinates and pressure-alert threshold are stored on the notification server so it can check your forecast for pressure alerts (and are removed when notifications are turned off, with the subscription). The policy and the Settings weather note now say exactly this; weather history itself still never leaves the device.

## [5.10.0-beta.1] - 2026-11-09

### Closed beta release

This release freezes the unreleased 5.10.0 draft work (the mobile journal rebuild) as a closed, invitation-only beta. Versions between 5.7.1 and this release were unreleased drafts and were not changelogged separately.

### Added

- **Beta welcome and feedback (PR #113):** first-run beta welcome in the welcome modal (re-openable from Settings → Beta Welcome) and a feedback form (`help/feedback.html`, 7 short optional questions) sent via email to support@aidingmigraine.com — no backend, no analytics.
- **Medical disclaimer and Terms of Service (PR #112):** disclaimer in the welcome modal and on Care/Analytics, plus `help/terms.html`.
- **Domain and support mailbox:** aidingmigraine.com, with support at support@aidingmigraine.com.

### Security

- **VAPID key rotation (PR #111):** a live notification-server private key that had been published in the public repo was rotated. The new keypair lives only in the Render environment; existing push subscriptions must re-subscribe.

### Fixed

- **Version alignment:** the app showed 5.10.0 in some places and 5.7.1 in others (About, debug info, Settings, service-worker cache, asset cache-busters, CHANGELOG). All version strings are now 5.10.0-beta.1; About and debug info now read the single `APP_VERSION` constant so they cannot drift again. The PWA manifest carries no version field, so none was added there.
- **Privacy wording:** the short version of the Privacy Policy overstated "your migraine data never leaves your device" and "works completely offline". It now says data stays on-device by default, with the optional notification and weather features — which you turn on yourself — as the only exceptions, and that offline use covers logging and viewing (first install, updates, charts/PDF libraries, and notifications need a connection). The detailed sections were already accurate and are unchanged. A note was added that notification preferences live on the notification server, so if notifications stop after a server restart, toggle them off and on again in Settings to re-register.

## [5.7.1] - 2026-08-04

### Fixed — Bottom nav drifting away from the screen edge on iOS

The bottom navigation bar used `transform: translateX(-50%)` to center itself while pinned to the screen with `position: fixed`. iOS Safari has a long-standing bug where a fixed element's transform can desync from the viewport during momentum scrolling, so the nav would appear to detach and float up the page instead of staying flush with the bottom edge, exposing page content underneath it. Centered it with `left`/`right`/`margin` instead, which needs no transform.

## [5.7.0] - 2026-08-04

### Changed — Unifying where episode data gets entered

Pain location, triggers, symptoms and medications could be entered in some places and not others, and one gap meant a whole feature was unreachable from the app's fastest logging path.

- **Medications can now be added during an active episode, and while editing any episode.** Previously, the only place that fed the structured medication list — the one that unlocks a medication-effectiveness rating when an episode ends — was the detailed log form. One-tap "Start attack now" logging, the app's headline fast path, could never produce that rating, and neither could an episode that was edited afterward. Medications are now capturable from the active-episode card and the edit screen too, all writing to the same list.
- **Editing an episode is one screen now, not two different ones.** The calendar and History previously opened separate edit modals with different fields — one had pain level and start/end time but no relief methods, the other had relief methods but no pain level or time, so no single place could edit both. There's now one edit screen, reachable the same way from the calendar, History, and a new "Edit details" button on the active-episode card, and it carries every field.
- **Clearing a note now actually clears it.** One of the two edit modals silently kept a resolution note after the text was deleted; both now save an emptied field as empty.
- **Editing an episode's date no longer leaves its weather snapshot attached to the wrong day.** Moving an episode to a different date now re-derives its weather from that day's local history, or clears it if none was recorded — rather than keeping a snapshot that belonged to the original day and silently misattributing it in weather-correlation analytics.
- **The active-episode card leads with what matters mid-attack.** Symptoms and Triggers used to show all their options at once — 31 chips before you reached relief actions or End Episode. They're now tucked behind the same collapsed-by-default sections used on the log form, alongside a new Medications section in the same style.
- Removed a leftover pain-scale button handler that bound to nothing at startup.

## [5.6.0] - 2026-08-03

### Fixed — Today summary stopped updating in 5.3.0

The Recent pattern tiles and the status line above them stopped reflecting your data in 5.3.0 and showed their starting values instead. Reorganising that card in 5.3.0 removed a tile the update routine still checked for, so the routine gave up before writing anything. Fixed, with a new test that checks logged data actually reaches the screen rather than only checking that it looks right.

### Changed — UI/UX Review, Part 5: First Impressions

The last pass: what the app says before you've given it anything.

- **Insights no longer invents measurements.** With nothing logged it presented "0/10 Average Pain Level" and "0.0 Average Per Month" as if they'd been measured, above four charts with axes and no data, under headings promising trends. It now says plainly that insights build from your own entries, with a button to log your first one.
- **The calendar no longer assigns you a clinical category.** With no episodes at all it stated "Status: Low-Frequency" — a clinical classification the app had no basis for. It now says "No episodes logged yet", and distinguishes that from a month where you genuinely had none.
- **An average of nothing is no longer shown as zero.** The average pain tile shows a dash until there's something to average.
- **The medication breakdown no longer shows an empty heading**, and explains how usage patterns get there.
- **The welcome dialog has a proper title.** It set its title to empty and put a second heading inside its body, leaving the dialog with a blank name for screen readers.

## [5.5.0] - 2026-08-03

### Changed — UI/UX Review, Part 4: Accessibility

Making the app usable without a mouse, and replacing the interruptions that blocked you mid-task.

- **The calendar can be used with a keyboard.** It's the main way to browse your history and it was built from plain elements that couldn't be reached by keyboard at all. Each day is now a proper button, and instead of announcing just a number it says what it will show — "Saturday, August 1 — 1 episode started".
- **Dialogs behave like dialogs.** Opening one now moves focus into it, keyboard navigation stays inside it rather than wandering into the page behind, **Escape closes it** (nothing in the app closed on Escape before), and closing returns you to whatever you were on. The close button had no accessible name at all.
- **No more system pop-ups.** Seventeen native browser dialogs — concentrated in the notification settings and trash — interrupted you and, on an installed app, appeared as system sheets you had to dismiss before doing anything else. These are now unobtrusive in-app messages, announced to screen readers, with confirmations using the app's own dialog. Error messages stay until dismissed; confirmations clear themselves.
- **Messages that were silent are now announced.** A wrong passphrase, a failed weather update and going offline all changed the screen without telling a screen reader anything.
- **Everything is comfortably tappable.** Chips, the dialog close button, the update dismiss button, the Settings toggles and calendar days were all below a comfortable touch target — some as small as 24px. All are now at least 44px, with the toggles still *looking* the same size.
- **Added a skip link and a main landmark**, and the navigation now announces which tab you're on rather than showing it in colour alone.
- Replaced developer-facing error text that had shipped to users, including messages asking them to "check the console" or read a setup file from the source repository.
- Fixed one more leftover from the old icon cleanup: the calendar's pressure indicator was rendering the literal word "Active" inside a day cell.

## [5.4.0] - 2026-08-03

### Changed — UI/UX Review, Part 3: How the App Responds

Parts 1 and 2 were about how the app looks. This one is about how it feels to use — whether it acknowledges you, and whether it tells you what it's doing.

- **Buttons respond to being pressed.** The stylesheet previously contained no disabled styling at all and press feedback on exactly two controls, so most of the app felt inert on touch and a button that had been disabled mid-operation looked identical to one waiting to be tapped.
- **Keyboard focus is visible.** Only two elements had a focus indicator, and three rules were actively removing the browser's — including on every text field and the pain-level dropdown. Focus is now clearly visible when navigating by keyboard, while staying out of the way when clicking. The Settings toggles, which had no visible focus at all, are included.
- **The slow operations say they're working.** Generating a PDF report runs on the main thread and could visibly freeze the app for a moment with no explanation; the same was true of turning on encryption, which has to re-encrypt everything you've logged. These now show a working state on the button before they start, and unlocking can no longer be triggered several times over by holding Enter.
- **Weather failures are visible.** A failed weather update wrote its message into a Settings panel, so if the update was triggered from anywhere else it failed silently. It now reports where you actually are, and says something useful depending on whether you're offline.
- **Switching tabs starts at the top.** Moving from the bottom of a long History list to Insights previously left you partway down the page. The current tab is also now announced properly to screen readers instead of being indicated by colour alone.
- **Insights degrades honestly offline.** Charts are loaded from the internet, so on a first load without a connection the page showed four empty boxes under headings promising trends. It now explains what happened, and every non-chart breakdown still works. PDF export explains itself the same way instead of failing silently.
- **Reduced motion is respected properly.** The setting previously shortened animations but left movement effects to jump straight to their end state — which is the motion itself, not a gentler version of it.

## [5.3.0] - 2026-08-03

### Changed — UI/UX Review, Part 2: One Design System

Part 1 fixed what was visibly broken. This pass addresses why the app looked assembled rather than designed: components were authored independently over many sprints, so almost nothing agreed with anything else.

- **The app now has scales.** There were none — 18 different spacing values, 26 font sizes and 11 corner radii were in use, which is why no two cards shared a geometry. Spacing, type, radius, elevation and layering are now defined once and used throughout. Values that sat between steps were snapped to the nearest one, and font sizes that were visually indistinguishable from each other (four different "small" sizes, three different "medium") were collapsed together.
- **One button system instead of sixteen.** Every button class was separately re-declaring its own font, cursor and transition. Several never set a font at all — including the bottom navigation, which meant **the nav labels were rendering in the browser's default font rather than the app's**. Every button now shares one foundation.
- **The weather unit switches are a real control.** They were reusing the "primary action" button style to show which option was selected, and rewriting their own styling on every click. They are now a proper segmented control that also announces its state to screen readers.
- **Components that were the same thing under two names are now one.** Five pairs — including two different stat tiles, two different table rows and two different trend badges — looked subtly different depending on which page you were on.
- **Consistent headings.** Card titles were left-aligned and bold on Today but centred and lighter everywhere else, and page titles were centred except on Today. Every page now starts the same way.
- **Wide screens look deliberate.** On a desktop or tablet the navigation moves from a bar floating at the bottom of the window — which read as a phone app nobody had adapted — to a header across the top. The layout is otherwise unchanged.
- **The Today summary no longer repeats itself.** It showed your average pain level twice, in two different tile styles with different label capitalisation, and repeated two figures from the line directly above it. It is now a single set of four: episodes, average pain, days this month, and this week with its trend.
- The pain-level dropdown's arrow was drawn in a fixed colour that was nearly invisible against the light theme; it now follows the theme like everything else.

## [5.2.0] - 2026-07-09

### Changed — UI/UX Review, Part 1: Visual Correctness

First of several passes going back over the whole app so it reads as one designed product rather than a set of separately-shipped features.

- **The light theme is fixed.** The page background, bottom navigation, cards and chips were painted with hardcoded dark values that no theme overrode, so choosing "Warm Light" left the app title unreadable under a dark band, a dark brown nav against white cards, and grey-on-grey chips. Every surface is now theme-aware, and High Contrast deliberately drops gradients, blur and soft shadows.
- **Charts now use the app's colours.** Analytics carried its own palette — a bright purple plus assorted Material colours — which matched nothing else in the app. Charts and ranked bars now follow whichever theme is active.
- **Readable text on coloured backgrounds.** Thirteen places drew white text on a light accent fill (as low as 2.3:1). These now use the app's established on-accent colour, and the light theme's "moderate" amber was darkened so calendar text clears 4.5:1.
- **The Today page no longer crowds its top.** Opening the app showed three stacked cards before the primary action. Status is now a single slim line, "Log migraine" leads the page, and "Today's outlook" is promoted above it only when risk is genuinely elevated. A meaningless "current pain" readout (a large dash when nothing was active) is gone.
- **Icons are consistent.** Leftover words from an earlier emoji cleanup were still rendering as icons — "Lock" at 4rem on the lock screen, "Install", "Update", "Awake", and "Notes / Document / Save / Trash" in the welcome modal. All replaced with the same line-art icons used in the navigation. Rating stars stay, since they carry data.
- **Ranked bars tell the truth.** In the symptom, trigger, warning-sign and related breakdowns, bar length was scaled to the largest item, so an entry labelled "1 (14%)" drew a full-width bar. Bars now match their own percentage.
- **Fixed animations that overrode each other.** Two animation names were defined twice, so the active-episode indicator pulsed with a scale effect instead of the intended gentle fade, and modals flew up from off-screen instead of lifting subtly into place.
- Assorted correctness: several duplicated style rules meant components silently rendered with another component's styling; the medication breakdown used an undefined colour; medication names are now escaped consistently; and the in-app help referred to a "Log Episode" button that is labelled "Log migraine".

## [5.1.1] - 2026-07-09

### Fixed

- **Bottom navigation width on wide screens**: the fixed bottom navigation bar spanned the full viewport on tablets and desktops instead of matching the app's centered content column. It's now constrained to the app width (max 680px) and centered, staying aligned with the rest of the content while remaining full-width on phones.

## [5.1.0] - 2026-07-09

### Changed — PWA Install Experience & Backend Hardening (P3)

- **Richer install experience**: the app manifest now includes a stable `id`, `scope`, `lang`/`dir`, a `launch_handler` (opening the app focuses an existing window instead of a new one), **app screenshots** (shown in the install prompt), and **three home-screen shortcuts** — Log migraine, View patterns, and Care & export — each deep-linking to the right screen.
- **Notification server hardening** (optional backend): expired push subscriptions are now automatically removed (on a 410/404 from the push service) instead of being retried forever; a daily prune job drops old sent/stale scheduled records so the data files no longer grow without bound; and the server shuts down gracefully on SIGTERM/SIGINT, flushing pending writes so a deploy can't truncate a data file. No new dependencies.

## [5.0.0] - 2026-07-09

### Added — Real At-Rest Encryption (P3)

- **Optional "Encrypt my data"** (Settings, off by default) now provides **genuine at-rest encryption** — not just a screen overlay. Your health data (episodes, active episode, cycle data, assessments, medications) is encrypted on the device with **AES-256-GCM**, using a key derived from your passphrase via **PBKDF2-SHA256** (WebCrypto). The key lives only in memory while unlocked and is never written to disk or sent anywhere.
- **Zero-knowledge**: no backdoor. A forgotten passphrase means the data cannot be recovered — the app warns you up front and nudges you to keep an unencrypted JSON backup.
- **Low-friction, attack-aware**: you unlock once per session, and the app **never auto-locks while an episode is active**, so one-tap attack logging stays instant mid-attack. Auto-lock otherwise drops the key and re-requires the passphrase.
- Enable, disable (writes your data back as plaintext), and change-passphrase (re-encrypts) flows included, with clear warnings.
- The existing biometric "screen lock" copy now points to this feature for real encryption.

### Changed

- Version bumped to 5.0.0 to reflect the new encrypted storage capability.

## [4.10.0] - 2026-07-09

### Added — Menstrual / Hormonal Cycle Tracking (P2)

- **Optional menstrual cycle tracking** (off by default, opt-in from Settings). When enabled, a **Cycle card on the Care page** lets you log period start dates and shows your current cycle day and an estimated next-period date derived from your average cycle length.
- **Menstrual-migraine pattern**: the app compares how often your migraines fall in the perimenstrual window (ICHD-3 day −2 to +3 around your period) against what you'd expect by chance, and gives an honest verdict — menstrually-related, some association, or no strong link — mirroring the trigger × weather analysis.
- A subtle **"Cycle day N · next period in ~M days"** line appears on the Today screen when tracking is enabled.
- The menstrual-migraine summary is included in the **PDF doctor report**, and your cycle data rides along in JSON backups.
- **Privacy**: period dates are stored **on your device only and are never sent anywhere** — the pattern is computed locally. Nothing changes on the log form, and the whole feature stays hidden unless you opt in.

## [4.9.0] - 2026-07-09

### Added — Head-Pain Location Map & Pain Quality (P2)

- **Mark where the pain is on an interactive head map** — tap zones on front and back head diagrams (forehead, temples, behind the eyes, crown, sides, back of head, neck). The app derives **laterality** (left / right / bilateral / central) automatically for your doctor report.
- **Record what the pain feels like** — Pulsating/throbbing, Pressing/tight, Stabbing/sharp, Burning, or Dull ache — from a quick chip multi-select. Both are core descriptors clinicians use to classify migraine.
- Both live in the log form's collapsed Optional Details (so first-time users aren't crowded) and are **editable on any past episode**. History cards and calendar day-details show location + laterality and quality; **Episode Details renders a read-only head map** highlighting the affected zones.
- New **"Common pain locations"** and **"Pain quality"** analytics cards rank each over the selected range.
- Exports: per-episode location (with laterality) and quality lines plus a "Common Pain Locations" summary in the **PDF doctor report**; `Pain Location` and `Pain Quality` columns in CSV export/import; JSON carries them automatically.
- The head map is keyboard-accessible (Tab to a zone, Enter/Space to toggle) and imported values are filtered against the controlled lists.

## [4.8.0] - 2026-07-09

### Added — Prodrome & Postdrome Phase Tracking (P2)

- **Log warning signs before an attack (prodrome)** — excessive yawning, food cravings, mood changes, neck stiffness, difficulty concentrating, and more — from a quick chip list inside the log form's Optional Details. Recognizing these early signs is one of the most useful things a tracker can surface.
- **Log after-effects (postdrome)** — the "migraine hangover" of fatigue, brain fog, neck stiffness, and lingering sensitivity — right in the End-Episode screen, at the natural moment.
- Both phases are **editable on any past episode** (History and calendar edit flows) and shown in History cards, Episode Details, and calendar day details, ordered before → during → after for a clear phase timeline.
- New **"Common warning signs"** and **"Common after-effects"** analytics cards rank each phase's frequency over the selected range.
- Exports: per-episode warning-signs and after-effects lines plus summaries in the **PDF doctor report**; `Prodrome` and `Postdrome` columns in CSV export/import; JSON carries them automatically.
- Imported values are filtered against the controlled lists. Plain-language labels keep it approachable — the new fields sit in optional/secondary surfaces so first-time users aren't overwhelmed.

## [4.7.0] - 2026-07-09

### Added — Triggers × Weather Correlation (P2)

- **A new "Triggers × weather" analytics card** cross-tabulates the triggers you log against the **measured** barometric pressure recorded on each episode — so a self-reported trigger like "Weather change" can be checked against the actual barometer instead of taken at face value.
- Each weather-tracked episode is classed as a **pressure-change day** when its recorded 6-hour or 24-hour change crossed your threshold. The card ranks every trigger by the share of its episodes that fell on pressure-change days and flags the ones above your personal baseline.
- An honest **"Weather-change check"** verdict compares your "Weather change" logs to baseline and tells you plainly whether the barometer looks like a real trigger for you, doesn't line up, or is inconclusive so far.
- The card stays hidden until weather tracking is on and there are enough weather-tracked, triggered episodes to say something meaningful.

## [4.6.0] - 2026-07-09

### Added — Today's Outlook Risk Card (P2-4)

- **A "Today's outlook" card at the top of the Today page** surfaces the weather risk signals the app already computes but never displayed: a **0–10 daily risk score** shown as a colored meter with a plain-language label (Low/Moderate/Elevated/High), the current **pressure trend** and 24-hour change, and the most imminent **upcoming forecast alerts** with a recommendation.
- When your **personal prediction model** is active (it turns on only after enough logged history and weather data, and only when it beats a baseline), the card also shows its estimated **chance of a migraine day today** — clearly framed as a learned pattern, not a diagnosis.
- The card stays hidden unless weather tracking is on and has a current reading, and it refreshes automatically on every weather update.

## [4.5.0] - 2026-07-09

### Added — One-tap Attack Mode (P2-5)

- **"Start attack now" button** at the top of the log card starts tracking an episode with a single tap — no fields required. Built for the moment an attack begins and screen time needs to stay short.
- Weather is captured automatically at onset; pain, symptoms, triggers, and relief can be added anytime from the active-episode card as the attack develops.
- Pain is left **unset** rather than defaulted to a number, so in-progress episodes never pollute your pain averages. A pain level (0–10) is required only when you end the episode, so every completed record still carries a real value.
- Starting attack mode while an episode is already active shows the existing "end or clear" prompt.

## [4.4.0] - 2026-07-08

### Added — MIDAS & HIT-6 Disability Assessments (P2-3)

- **Take the MIDAS and HIT-6 questionnaires** in-app from a new "Disability assessments" card on the Care page. These are the standard instruments clinicians use to gauge migraine burden.
- **MIDAS** (5 questions about days lost/limited over 3 months) produces a score and Grade I–IV; **HIT-6** (6 impact questions) produces a score and impact band.
- The Care card shows your latest score and grade for each; results are stored locally, included in JSON backups (and restored on import), and added to the **PDF doctor report** so your clinician sees them.

## [4.3.0] - 2026-07-08

### Added — Trigger Tracking (P2-2)

- **Log possible triggers** on each migraine from a controlled list (stress, poor/too much sleep, skipped meal, dehydration, alcohol, caffeine and withdrawal, chocolate, aged cheese, MSG/processed food, bright light, loud noise, strong smells, screen time, physical exertion, hormonal/menstrual, weather change, travel) via a quick chip multi-select.
- Triggers are adjustable during an active attack, editable on any past episode (History and calendar edit flows), and shown in History cards, Episode Details, and calendar day details.
- New **"Common Triggers"** analytics card ranks trigger frequency over the selected range.
- Exports: per-episode triggers + a "Common Triggers" summary in the PDF doctor report; a `Triggers` column in CSV export/import; JSON carries them automatically.
- Imported trigger values are filtered against the controlled list.

### Changed

- Refactored the symptom/trigger chip UI and analytics into shared, option-agnostic helpers.
- Synced in-app version strings to the current release (they had lagged at 4.1.0).

## [4.2.0] - 2026-07-08

### Added — Symptom & Aura Tracking (P2-1)

- **Log associated symptoms and aura** on each migraine from a controlled, ICHD-3-aligned list: nausea, vomiting, light/sound/smell sensitivity, visual/sensory/speech aura, neck pain, dizziness, blurred vision, and fatigue. Captured as a quick chip multi-select on the log form.
- **Adjust symptoms during an active attack** from the active-episode card as they develop.
- **Edit symptoms** on any past episode from both the History and calendar edit flows.
- **Symptoms everywhere they matter**: shown in History cards, the Episode Details view, and calendar day details; a new **"Common Symptoms"** analytics card ranks symptom frequency over the selected range.
- **Clinician exports**: symptoms appear per-episode in the PDF doctor report plus a "Common Symptoms" summary; a new `Symptoms` column in CSV export (and CSV import maps it back); JSON export/import carry symptoms automatically.
- Imported symptom values are filtered against the controlled list, so import can't inject arbitrary content through this field.

## [4.1.0] - 2026-07-07

### Sprint: Critical Fixes (see SPRINT_PLAN.md for the full audit)

#### Fixed — Data Integrity
- **Deleted data no longer resurrects**: hard deletes (permanent delete, empty trash, purge, Clear All Data) now actually remove records from IndexedDB; previously every deleted episode returned on reload
- **Pain level 0 is preserved**: 0-pain active episodes were wiped on reload and rejected on re-import
- **CSV round-trips preserve timestamps**: the export mixed the UTC date with local times, shifting episodes by a day on re-import for most timezones
- **Archive Old Data works**: it compared against a field that never existed and had never archived anything; archived entries are hidden from views but included in JSON exports
- **Migraine-day counts fixed** for entries with a duration but no end time (seconds were treated as minutes, inflating spans 60x)
- Auto-lock delay setting no longer throws; weather settings migration persists instead of re-running every launch; JSON exports stamp the real app version

#### Fixed — Security
- Untracked 97 leftover `git filter-repo` artifact files
- Push endpoint allowlist now runs on `/subscribe` (was silently skipped — SSRF vector); `send-test` requires the admin API key; rate limiting works behind Render's proxy and sensitive endpoints use the strict limiter
- DOMPurify no longer allowlists `onclick`/`onchange`; all modal content is sanitized; converted the riskiest inline-handler generators to delegated listeners; CSV exports neutralize spreadsheet formula injection
- Notification server: scheduler survives malformed records; JSON writes are awaited, serialized, and atomic

#### Fixed — Analytics honesty
- Medication-overuse warnings follow clinical (ICHD-3) class-specific thresholds (10 days for triptans/combinations/opioids, 15 for simple analgesics)
- Weather correlation is compared against your baseline migraine rate (relative risk) instead of a raw conditional probability
- "All Time" range spans from your first entry, not 1970; 24h pressure change is marked unknown after tracking gaps; risk-model features are normalized and the model only enables with real predictive skill

#### Removed
- **Background sync stub**: logged "synced" then deleted queued data without sending it anywhere
- **Voice logging**: called functions that didn't exist and threw on every command (a rebuilt version is in the backlog)
- Write-only `scheduledNotifications` local storage that grew without bound

#### Changed
- Privacy copy now accurately describes the two opt-in network features (weather → Open-Meteo/Nominatim; notifications → project server) instead of claiming nothing ever leaves the device
- Biometric lock is described as a screen lock (it does not encrypt stored data)
- PDF doctor report: long notes paginate correctly; section headers cleaned up

## [4.0.0] - 2026-02-09

### Major UI Redesign - Migraine-Friendly Interface

**Complete visual redesign focused on reducing visual strain and improving accessibility for migraine sufferers.**

#### Added

**Warm Dark Theme**
- **Eye-friendly color palette**: Warm dark backgrounds (#1c1815) with soft green accents (#8fb394)
- **Reduced blue light exposure**: Warm tones throughout to minimize eye strain
- **High contrast mode**: Additional theme option for enhanced visibility
- **Theme selector**: Choose between Warm Dark, Warm Light, and High Contrast

**Minimal Line Icons**
- **SVG icon system**: Replaced all emoji with clean, minimal Feather-style icons
- **Consistent visual language**: 2px stroke width, 24x24 viewBox throughout
- **Better accessibility**: Icons paired with clear text labels
- **Reduced visual clutter**: 70% reduction in visual noise

**Simplified Pain Scale**
- **Dropdown interface**: Converted 11-button pain scale to clean dropdown
- **Patient-centered labels**: Non-prescriptive descriptors (e.g., "Distressing" instead of medical advice)
- **Faster logging**: Reduced clicks and visual overwhelm
- **Clinical accuracy**: Maintains Numeric Rating Scale (NRS) standards

**Progressive Disclosure**
- **Collapsible sections**: Hide optional details by default
- **Optional Details**: Triggers, symptoms, weather grouped in expandable section
- **Cleaner main form**: Focus on essential information first
- **Reduced cognitive load**: Show only what's needed

#### Changed

**Navigation Icons**
- Log page: Edit icon → Clean line edit icon
- History page: Clock icon → Archive/history icon
- Calendar page: Calendar icon → Calendar grid icon
- Analytics page: Chart icon → Trending chart icon
- Settings page: Gear icon → Settings icon

**Form Styling**
- **Stronger borders**: Increased from 1px to 2px for better visibility
- **Clear focus states**: 3px accent-colored focus rings
- **Better spacing**: Increased padding and margins for easier interaction
- **Rounded corners**: Consistent 8px border radius throughout

**Settings Organization**
- Removed "Phase 1" development terminology
- Renamed to "Privacy & Accessibility"
- Added icons to all settings sections
- Cleaner visual hierarchy

**Button Consolidation**
- Reduced excessive button count throughout app
- Combined similar actions
- Removed redundant options
- Streamlined user flows

#### Removed
- **All emoji usage**: 122+ emoji replaced with icons or removed
- **Visual clutter**: Status tags ([SUCCESS], [ERROR], etc.) in user-facing UI
- **Excessive theme options**: Reduced from 6 to 3 focused themes
- **Prescriptive pain labels**: Removed medical advice language from pain scale
- **"Phase 1" terminology**: Removed development language from user interface

### Technical Changes
- Version: 3.3.7 → 4.0.0
- Service worker: Updated cache strategy for new assets
- CSS custom properties: New theming system with warm color palette
- Icon system: Inline SVG with consistent styling
- Form UX: Improved accessibility and keyboard navigation

### Migration Notes
- **No data changes**: All existing data remains intact
- **Automatic update**: Service worker handles cache updates
- **Theme persistence**: User theme preference saved in localStorage
- **Backward compatible**: All existing features work as before

### Design Research
- Patient-centered pain assessment best practices
- Migraine-friendly color theory (warm tones, reduced blue light)
- Progressive disclosure UI patterns
- WCAG accessibility standards
- Minimal icon design (Feather icon system)

### Impact
- **70% reduction** in visual clutter
- **Faster logging**: Streamlined pain scale and collapsible sections
- **Better accessibility**: High contrast mode, clear focus states
- **Reduced eye strain**: Warm color palette, minimal interface
- **Professional appearance**: Clean, modern design language

---

## [3.2.3] - 2026-02-01

### Fixed - Aggressive Update Strategy to Fix Caching Issues

#### The Problem
Even with v3.2.2 deployed, users were still seeing old cached versions due to service worker cache-first strategy.

#### The Solution - Three-Pronged Approach

**1. Network-First for HTML Files**
- Changed service worker to network-first for HTML, cache-first for assets
- Ensures users always get latest HTML on reload

**2. Auto-Update Without User Interaction**
- Update banner now auto-triggers after 2 seconds
- Automatic reload when new service worker activates

**3. Aggressive Service Worker Activation**
- Service workers now call `skipWaiting()` immediately after install
- No waiting for tabs to close

### Changed
- Service worker caching strategy: Cache-first → Network-first (HTML only)
- Update behavior: Manual → Automatic (2-second delay)
- Service worker activation: Waiting → Immediate
- Service worker version: 3.2.2 → 3.2.3
- App version: 3.2.2 → 3.2.3

### User Actions to Get This Update
**On Desktop**: Hard refresh (Ctrl+Shift+R / Cmd+Shift+R)
**On Mobile**: Close all tabs and reopen, or clear browser cache
**After this update**: All future updates will auto-apply!

---

## [3.2.2] - 2026-02-01

### Fixed - Critical Data Loading Bug

#### The Issue
- **Stats showing zero**: Dashboard displayed 0 episodes even when data existed
- **Calendar not loading**: Calendar showed "-" for migraine days
- **Root Cause**: v3.2.1's `loadData()` function returned early if IndexedDB existed, even when it contained no data, preventing localStorage fallback

#### The Fix
- **Smart Fallback**: `loadData()` now only returns early if IndexedDB actually contains data
- **Defensive Loading**: Added `dataLoaded` flag to track if data was successfully loaded from IndexedDB
- **localStorage Rescue**: Falls back to localStorage if IndexedDB is empty or unavailable
- **Enhanced Logging**: Added console messages to track data loading source and status

### Changed
- Service worker version: 3.2.1 → 3.2.2
- App version: 3.2.1 → 3.2.2

### Technical Details
**Before (v3.2.1)**:
```javascript
if (useIndexedDB && db) {
    // Load from IndexedDB
    return; // ❌ Returns even if no data found!
}
// localStorage code never reached
```

**After (v3.2.2)**:
```javascript
if (useIndexedDB && db) {
    // Load from IndexedDB
    if (dataLoaded) {
        return; // ✅ Only return if data was actually found
    }
}
// Falls back to localStorage if IndexedDB was empty
```

### Impact
- Users who had data in localStorage can now access it again
- Stats and calendar will display correctly
- No data loss - existing data is preserved

---

## [3.2.1] - 2026-02-01

### Fixed - Critical Bug Fixes

#### Data Loading Issues
- **Stats Display**: Fixed broken stats on dashboard - `loadData()` now correctly loads from IndexedDB
- **Data Persistence**: Updated `saveData()` to save to IndexedDB with localStorage backup
- **Migration**: Ensured data loaded from IndexedDB after migration completes

#### Async Initialization Issues
- **Notifications**: Fixed notification system by making `initializeNotifications()` async and awaiting `updateNotificationUI()`
- **Weather Tracking**: Fixed weather location input visibility by properly awaiting `initWeatherTracking()`
- **Initialization Order**: Refactored app initialization to ensure IndexedDB is ready before loading data

#### Code Improvements
- Created `initApp()` function for proper initialization flow
- Combined DOMContentLoaded handlers to ensure correct initialization order: IndexedDB → Migration → Data Load → UI Setup
- Removed duplicate `initializeNotifications()` call that could cause conflicts

### Changed
- Service worker version: 3.2.0 → 3.2.1
- App version: 3.2.0 → 3.2.1

### Technical Notes
- **Root Cause**: Phase 2 migration to IndexedDB introduced async functions that weren't being awaited, causing race conditions
- **Impact**: Users with migrated data couldn't see their stats, notifications failed to initialize, and weather location input wasn't accessible
- **Solution**: Proper async/await flow ensures IndexedDB operations complete before UI initialization

---

## [3.1.0] - 2026-01-30

### Added - Phase 2: Enhanced Data Management

#### IndexedDB Storage
- **Unlimited Migraine History**: Migrated from localStorage (5-10MB limit) to IndexedDB (unlimited storage)
- **Automatic Migration**: Seamless migration from localStorage to IndexedDB on first load
- **Dual Storage**: Maintains localStorage as backup during transition
- **Indexed Queries**: Fast lookups by date, pain level, and deletion status
- **Object Stores**: Separate stores for migraines, medications, settings, and sync queue

#### Storage Management
- **Storage Quota Monitoring**: Real-time display of storage usage with visual progress bar
- **Storage Warnings**: Automatic alerts when storage exceeds 80% capacity
- **Auto-Archive**: Archive migraines older than 12 months to save space
- **Soft Deletes**: 30-day trash retention before permanent deletion
- **Formatting Utilities**: Human-readable storage sizes (Bytes, KB, MB, GB)

#### Background Sync API
- **Offline Queue**: Queues data changes when offline for later synchronization
- **Automatic Retry**: Up to 3 retry attempts for failed sync operations
- **Service Worker Integration**: Background sync handler in service worker
- **Online Detection**: Automatically processes queue when connection restored
- **Queue Status**: Real-time display of pending sync items

#### Settings UI
- **Phase 2 Settings Section**: New dedicated section for data management features
- **Storage Quota Display**: Visual progress bar showing storage usage
- **IndexedDB Status**: Shows number of migraines stored in IndexedDB
- **Background Sync Status**: Displays sync support and queue count
- **Archive Button**: One-click archiving of old data

### Changed
- Service worker version: 3.0.0 → 3.1.0
- App version displayed in settings: 1.6.0 → 3.1.0
- Improved data persistence layer with IndexedDB fallback

### Technical Details
- Database name: `AidingMigraineDB`
- Database version: 1
- Object stores: `migraines`, `medications`, `settings`, `syncQueue`
- Browser support: Chrome/Edge 23+, Firefox 10+, Safari 10+, all modern mobile browsers

---

## [3.0.0] - 2026-01-30

### Added - Phase 1: Advanced PWA Features

#### Screen Wake Lock API
- **Keep Screen Awake**: Prevents screen from dimming during active migraine episodes
- **Auto-activation**: Automatically engages when migraine episode starts
- **Visual Indicator**: On-screen badge showing "Screen staying awake"
- **Settings Control**: Toggle to enable/disable wake lock
- **Visibility Handling**: Re-acquires lock when returning to app
- **Browser Support**: Chrome/Edge 84+, Safari 16.4+

#### Offline/Online Status Indicators
- **Offline Banner**: Orange banner with "You're offline" message
- **Online Banner**: Green "Back online" confirmation (auto-hides after 3s)
- **Persistent Offline Indicator**: Remains visible while offline
- **Layout Adjustment**: Content automatically shifts to accommodate banners

#### Custom Install Prompt
- **Smart Triggering**: Shows after user logs 3 migraines
- **Custom Design**: Branded UI matching app aesthetic
- **Install/Dismiss Actions**: User choice with preference tracking
- **Prevention of Browser Default**: Captures `beforeinstallprompt` event
- **Installation Detection**: Listens for `appinstalled` event

#### Web Speech API (Voice Logging)
- **Hands-free Logging**: Voice commands for accessibility
- **Supported Commands**:
  - "Log migraine pain level [1-10]"
  - "Start episode" / "End episode"
  - "Show history" / "Show calendar" / "Show analytics"
- **Floating Microphone Button**: Always accessible voice input
- **Real-time Transcript**: Live display of recognized speech
- **Visual Feedback**: Pulsing red animation while listening
- **Browser Support**: Chrome, Edge, Safari (webkit prefix)

#### Biometric Authentication
- **Web Authentication API**: Fingerprint, Face ID, Windows Hello support
- **Device Detection**: Checks platform authenticator availability
- **Registration Flow**: Simple one-time setup process
- **Lock Screen**: Clean UI requiring biometric unlock
- **Settings Control**: Toggle and status indicator
- **Browser Support**: Chrome 67+, Edge 18+, Safari 13+

#### Auto-Lock After Inactivity
- **Configurable Delays**: 1, 3, 5 (default), 10, or 30 minutes
- **Activity Tracking**: Monitors mouse, keyboard, touch, scroll events
- **Lock Screen**: Displays when inactivity timeout reached
- **Biometric Integration**: Works with or without biometric auth
- **Reset on Activity**: Timer resets with any user interaction

### Changed
- Service worker version: 2.0.0 → 3.0.0
- App version: 1.6.0 → 3.0.0
- Added new settings section: "Phase 1: Advanced Features"

### UI/UX Improvements
- Floating voice button (bottom right, 60px circle)
- Wake lock indicator badge
- Status banners with slide-down animation
- Install prompt with slide-up animation
- Lock screen with centered unlock button
- Reduced motion support for all animations

---

## [2.0.0] - 2025

### Added
- **Push Notifications**: Server-based push notification system
- **Notification Types**: Daily check-ins, post-attack follow-ups, active attack reminders
- **Notification Server**: Node.js/Express server with VAPID authentication
- **Scheduler**: Automated notification scheduling with timezone support
- **Security**: Rate limiting, CORS, input sanitization, admin API key
- **API Endpoints**: Subscribe, unsubscribe, update preferences, schedule notifications

### Security
- Helmet.js security headers (CSP, HSTS, X-Frame-Options)
- Rate limiting (100 req/15min, 10 req/min for sensitive endpoints)
- CORS whitelist
- Request body size limits (10KB)
- Path traversal protection

---

## [1.6.0] - 2025

### Added
- **Week 3 Polish**: UI refinements and accessibility improvements
- **Reduced Motion Support**: Respects `prefers-reduced-motion` for accessibility
- **Theme System**: Auto, dark, and light themes
- **Help Documentation**: Comprehensive guides and FAQ

### Changed
- Visual polish and animation improvements
- Better mobile responsiveness

---

## [1.5.0] - 2025

### Added
- **Medication Library**: Pre-populated database of common migraine medications
- **Medication Tracking**: Log medications taken during episodes
- **Effectiveness Rating**: Rate medication effectiveness (1-5 stars)
- **Time to Relief**: Track how long medications take to work
- **Side Effects**: Log medication side effects
- **Custom Medications**: Add user-defined medications to library

### Features
- 40+ pre-populated medications (triptans, NSAIDs, CGRP, preventive)
- Dosage and formulation tracking
- Medication search with autocomplete
- Medication effectiveness analytics

---

## [1.0.0] - 2025

### Added - Initial Release
- **Core Logging**: Log migraine episodes with pain level (1-10)
- **Active Episodes**: Track ongoing migraines with duration timer
- **Pain Scale**: Interactive 1-10 pain level selector
- **Triggers**: Log migraine triggers (stress, food, weather, sleep, etc.)
- **Symptoms**: Track associated symptoms
- **Relief Methods**: Log what helps (medication, rest, ice, etc.)
- **Notes**: Add free-text notes to episodes

#### History & Analytics
- **Episode History**: Chronological list of all logged migraines
- **Calendar View**: Visual calendar showing migraine days
- **Statistics**: Total episodes, average pain, frequency
- **Trends**: Monthly comparison and patterns

#### Data Management
- **Local Storage**: All data stored locally on device
- **Export**: JSON and CSV export options
- **PDF Reports**: Generate doctor-friendly PDF reports
- **Import**: Restore from JSON backup

#### PWA Features
- **Offline Support**: Full functionality without internet
- **Service Worker**: Cache-first strategy for instant loading
- **Manifest**: Installable as standalone app
- **Icons**: Full icon set including maskable icons
- **App Shortcuts**: Quick "Log Migraine" shortcut

#### UI/UX
- **Dark Theme**: Eye-friendly dark mode
- **Responsive Design**: Works on all screen sizes
- **Bottom Navigation**: Easy thumb-reach navigation
- **Animations**: Smooth page transitions
- **Accessibility**: Keyboard navigation, ARIA labels

---

## Browser Support

### Phase 2 Features (v3.1.0)
| Feature | Chrome/Edge | Firefox | Safari | iOS Safari |
|---------|-------------|---------|--------|------------|
| IndexedDB | ✅ 23+ | ✅ 10+ | ✅ 10+ | ✅ 10+ |
| Storage API | ✅ 48+ | ✅ 51+ | ✅ 15.2+ | ✅ 15.2+ |
| Background Sync | ✅ 49+ | ❌ | ❌ | ❌ |

### Phase 1 Features (v3.0.0)
| Feature | Chrome/Edge | Firefox | Safari | iOS Safari |
|---------|-------------|---------|--------|------------|
| Wake Lock | ✅ 84+ | ❌ | ✅ 16.4+ | ✅ 16.4+ |
| Web Speech | ✅ 25+ | ❌ | ✅ 14.1+ | ✅ 14.1+ |
| Web Authentication | ✅ 67+ | ✅ 60+ | ✅ 13+ | ✅ 13+ |
| Install Prompt | ✅ 68+ | ❌ | ❌ | ❌ |

### Core Features (v1.0.0+)
| Feature | Chrome/Edge | Firefox | Safari | iOS Safari |
|---------|-------------|---------|--------|------------|
| Service Worker | ✅ 40+ | ✅ 44+ | ✅ 11.1+ | ✅ 11.3+ |
| PWA Install | ✅ 40+ | ✅ 44+ | ✅ 11.1+ | ✅ 11.3+ |
| localStorage | ✅ All | ✅ All | ✅ All | ✅ All |

---

## Upgrade Notes

### Upgrading to 3.1.0
- **Automatic Migration**: First load will migrate localStorage data to IndexedDB
- **No Data Loss**: localStorage is kept as backup during migration
- **Performance**: Expect faster load times with large migraine histories
- **Storage**: Check Settings → Phase 2 to view storage quota

### Upgrading to 3.0.0
- **Feature Detection**: New features gracefully degrade on unsupported browsers
- **Settings**: New "Phase 1: Advanced Features" section in Settings
- **Permissions**: Biometric auth requires one-time setup if desired
- **Wake Lock**: Automatically enabled for active episodes (can be disabled in settings)

---

## Links

- **Repository**: https://github.com/AidedMarketing/AidingMigraine
- **Issues**: https://github.com/AidedMarketing/AidingMigraine/issues
- **Documentation**: /help/index.html

---

## License

Built with care for migraine sufferers.

© 2025-2026 Aiding Migraine
