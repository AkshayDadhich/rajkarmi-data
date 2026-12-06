# RajKarmi data

Public data files read by the RajKarmi app (Rajasthan government employees' app):

- `manifest.json` — which data is published, and its version
- `holidays_<year>.json` — the holiday list for a year (Rajasthan Government, High Court, stock market)
- `privacy.html` — the app's privacy policy (linked from the Play Store listing and the app)

The app checks `manifest.json` and downloads a year's list again whenever `holidays.version` goes up.
Each year file is the complete list for that year; bump the version after changing any file.

`da.history` lists Rajasthan DA rates, oldest first; the last one is the current rate. After a DA
hike, add a line (`{ "from": "<date it applies from>", "percent": <rate> }`) and bump `da.version`.
The salary calculators and the DA arrear calculator pick it up on the next app start.

## menu.json

Sets the order, names and seasonal highlights of the app's menus. The app reads it on every start
(no version bump needed). If the file is missing or not valid JSON, the app keeps the last good copy.
Anything left out keeps the app's built-in choice.

Feature ids: `tax`, `pay8`, `salary`, `arrear`, `payfix`, `pension`, `siloan`, `days`, `about`
(the Utilities list), plus `calendar` and `news` (home quick tiles and highlights only).

- `utilities`: the Utilities list in order. An entry is an id, or
  `{ "id": "tax", "title": …, "subtitle": …, "badge": …, "hidden": true }`. Ids not listed follow in
  the app's order; `"hidden": true` removes one.
- `quick`: the home screen's quick tiles, in order (same entry format). Empty = the app's own six (income tax first).
- `highlights`: features in season, from `from` to `to` (both days included, `YYYY-MM-DD`). While
  in season a feature moves to the top of Utilities with a highlight and its `badge`, and the first
  one in season gets a banner on the home screen. Put the one that should win first. Optional
  `"places": ["home"]` or `["utilities"]` limits where it shows.
- `strings`: other texts by key: `utilities_title`, `utilities_subtitle`, `quick_access`,
  `nav_home`, `nav_calendar`, `nav_utilities`, `nav_news`, `nav_more`.

Any text can be `"same in both languages"` or `{ "hi": "…", "en": "…" }`. Unknown ids and keys are
ignored, so an older app is never broken by a newer file.

Holiday dates are taken from the calendars published by the respective authorities. Please confirm
against the official notification before relying on them.
