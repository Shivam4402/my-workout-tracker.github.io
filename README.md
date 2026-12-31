# Workout Tracker (Android-friendly PWA)

## Run it
1. Extract the ZIP.
2. Host the folder on an HTTPS static host (for example GitHub Pages, Netlify, or your own HTTPS server).
3. Open the hosted URL in Chrome on Android.

## Add to Android home screen
In Chrome, open the app URL → tap ⋮ → **Add to Home screen** or **Install app** → confirm.

## Offline and storage
After the first successful online load, the service worker caches the app shell. The tracker then works offline in the same browser on that device. Workout data is stored in browser localStorage and remains after closing the app. It is not synced to a server. Do not clear Chrome site data; export JSON backups regularly. Import merges sessions by ID.

## Cycle
The six-day cycle defaults to Pull, Push, Legs, Rest, Pull variation 2, Push variation 2. In Settings → Customize your training split, use each day's dropdown to assign Pull, Push, Legs, Rest, or either variation. Set the correct Day 1 date in Settings.

## What was not tested
This package was generated but not run on a physical Android device or deployed to an HTTPS host in this session. Install prompts, service-worker caching, offline relaunch, storage limits, and device-specific keyboard behavior therefore need real-device testing. Browser storage can be cleared by the user or evicted by the browser.

## Android install fix
This package includes 192×192 and 512×512 PNG app icons and an updated manifest/service worker. Upload the complete folder, including `icons`, to HTTPS. Then reload the site and try Install app again. If Brave still shows the old install status, clear the site's cached data and revisit the URL. Create shortcut remains a fallback but may open in the browser.


Exercise-list fix: legacy literal `\\n` separators are converted to separate exercise names; dropdowns now use one option per exercise. Existing workout history is preserved.


Workout screen update: date and Workout split dropdown are together. Select Pull, Push, Legs, Rest, Pull Variation 2, or Push Variation 2 per session. Changing split asks whether to load its default exercises or keep current exercise entries. The chosen split is saved with the workout. Typography is now a clearer modern sans-serif while retaining the retro palette.


## Version 5 JavaScript repair
Fixed a stray literal newline escape that caused a JavaScript parse error and prevented the app's controls from initializing. The script passed Node.js syntax validation before packaging. Service-worker cache version was bumped to v5.


## Split-linked exercise dropdowns (v6)
Changing Workout split immediately replaces the exercise cards with the selected split's exercise list. Each exercise dropdown is filtered to that split's list rather than showing exercises from every workout day. Rest displays a rest-day message. The confirmation dialog has been removed to keep selection simple.
