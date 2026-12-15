# Custom Android TV Launcher — Complete Specification (`SPEC.md`)

A unified Android TV / Google TV launcher specification combining **Vesper Home** (`KC900/vesper-home`) and **BeaconHome** (`antgash/BeaconHome`) with custom media, organization, shortcut, dock, screensaver, and layout snapshot features.

---

## 1. Core Vision & Design Principles

* **Calm, Glanceable First View:** Open onto a clean top-of-screen dock over full-bleed backdrop artwork so your most-used apps are immediately accessible at rest, while scrolling down reveals deeper rows and widgets.
* **No Algorithmic Noise by Default:** Replace "For You" and "Recommended" shelves with a deliberate, user-controlled **Watchlist** row.
* **Modular & Future-Proof:** Keep state models versioned, separate profile state from device-level system controls, route actions through shared handlers, and build one small feature at a time.

---

## 2. Top Chrome & Status Bar

Include a cohesive top chrome / status bar with predictable D-pad focus and clear visibility rules:

* **Time & Weather Pills:** Live clock and weather chips tucked cleanly into the top bar.
* **Profile Switcher:** Fast household profile switching that immediately loads that profile's *Continue Watching*, Watchlist, collections, and layout preferences.
* **Launcher Search:** Instant search across installed apps, folders, collections, and media titles.
* **Shortcuts Button:** Dedicated top-bar button for opening the direct-launch **Shortcuts** list from either the homescreen or the screensaver.
* **Now Playing Island:** Compact top-bar indicator showing active media playback state, title, and artist/episode context, with quick transport/return-to-player actions and clean auto-hiding when idle or in full ambient/screensaver mode.
* **Adblocker, TV Inputs, Settings & Updater:** Quick controls for ad blocking (such as NextDNS / DNS rules), TV input switching, two-panel settings, and an update badge when a new release is available.

---

## 3. Favorites App Bars (Switchable Vesper & Beacon Styles)

Support swapping between two distinct favorites bar styles in settings, each with its own independent configuration and **unlimited** pinned apps:

* **Vesper Home Style Bar:**
  * Compact dock layout over the initial view with Vesper-style framing, custom icon / QR icon support, and smooth horizontal scrolling for unlimited pinned apps.
* **BeaconHome Style Bar:**
  * Multi-style pinned dock supporting *Pill*, *Circle*, or *Cards* shapes with unlimited pinned apps, row-position memory, and clean left/right boundary stops.
* **Per-Style Customization Preservation:** Store pinned apps, shapes, and display preferences per bar style so switching between Vesper and Beacon bars never overwrites either style's setup.

---

## 4. Home Shelves, Watchlist & Continue Watching

* **Watchlist Row:** User-curated row of saved movies and shows (replacing "For You" and "Recommended"). Supports **Add to Watchlist** and **Remove from Watchlist** directly inside quick long-press menus as well as on the details screen.
* **Continue Watching (BeaconHome Behavior + Circle-to-Pill Focus):**
  * Displays watch progress, remaining time, and calculated "done by" wall-clock time across *Rings*, *Pills*, and *Poster Cards*, with long-press actions (*Go to details*, *Start from beginning*, *Mark as watched*, *Remove*, and *Add to Watchlist* / *Remove from Watchlist* where applicable).
  * **Circle-to-Pill Focus Transition:** In *Continue Watching* circle mode, unfocused items stay compact circles for a tidy row look and smoothly expand into a pill showing title, remaining time, and "done by" time when focused—collapsing back when focus leaves.
* **Shared Folders & Homepage Folder Rows:** Create folders once and display them as folder tiles in the App Drawer and—when enabled—as dedicated horizontal rows on the homepage with shared membership and focus memory.
* **Curated Collections & Add-On Lists:** Support custom collections and Stremio-compatible add-on lists, with **per-folder and per-collection rules** (sort order, visibility, and display mode such as compact row vs. featured spotlight feed) and **content region / local awareness**.
* **Homepage Now Playing Widget & Embeddable Widgets:** Include a homepage **Now Playing** card/widget alongside built-in or Android `AppWidgetHost` widgets in configurable homepage slots with clean D-pad focus boundaries.

---

## 5. App Drawer, Tags, Long-Press Menus & Direct Shortcuts

* **Tag Filtering & Sorting:** Focusable tag bar at the top of the App Drawer to filter and
