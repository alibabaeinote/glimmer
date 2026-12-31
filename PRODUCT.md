# Glimmer / روزنه
A private, gentle Persian-first journal for recognizing good things alongside difficult experience. No mood scores, streak pressure, or mandatory positivity.

## V1.3 — Navigation decision
- First tab and initial view: **روشنایی‌ها**, the capture form for a good moment, a life anchor, or a mood-only check-in. The recorded journal stays accessible within this tab via یادداشت‌ها.
- Second tab: **آگاهی**, the dashboard of recent moments, anchors, daily and monthly moods, and counts.
- Keep the existing localStorage key and version-1 JSON backup envelope; do not reset or silently migrate records. All entries currently stay on the device.

## Future account version (requested, not implemented)
- Google sign-in (account creation or sign-in with Gmail/Google) and sign-out.
- Owner-isolated, durable database for moment, anchor, and mood records and sync across devices. Authenticate every request and scope every row to the authenticated user. Do not expose personal journal records publicly. Preserve local drafts and validate any import/migration with explicit confirmation; no duplicate entries or cross-account leakage.
- Keep export/import, test sign-in, sign-out, record persistence, device-to-device sync, unauthorized access and privacy before release. Select service/provider and obtain any needed user consent at implementation time.

## V1.4 — Awareness without judgment
Gratitude is expanded attention, not a strategy for replacing pain with pleasure. A pleasant moment and grief can coexist. No emotional ranking, positive/negative labels, happiness score, streak, or pressure to find a good moment. The form invites noticing what was worth seeing and allows a mood-only record or skipping mood. A mood label describes a moment, not the person.

The approved new labels (equal status, no good/bad grouping): سبک و آرام، تازه و روشن، شادمان و بازیگوش، سرزنده و پرشور، مشتاق و ذوق‌زده، وصل و در ارتباط، پذیرا و امیدوار، معمولی، سنگین، درهم. Previous mood IDs and literal labels remain recognized in stored records, reports, backups, and edits; no silent recoding. Descriptive labels are not diagnostic categories or a validated scale; charts show actual recorded counts only, without suggesting a desired distribution.

## V1.5 — Mood-responsive visuals
Every mood has a distinct geometric symbol and equally weighted visual card. Choosing a feeling updates a gentle background gradient in the capture header and mood preview, with the chosen label displayed, not scored. The response is reversible, no emotion implies failure, and reduced-motion preferences are respected. No changes to category identifiers or storage.

## V1.6 — Unified capture
Mood is first. Removed the introductory banner, kind-selection controls, and selected-card checkmark. The form accepts any combination of mood, optional moment, and optional asset; only a mood is enough. When both a moment and asset are recorded, save two records in one local-storage write with the mood attached just once to avoid doubling the mood counts. Existing single-record edits retain their original kind and ID. Native date/time input is contained inside a Persian display shell so the device picker can open without horizontal overflow.

## V1.7 — Clear mood boundaries
New choices reduced to seven: روشنایی و سبکی (felt ease/freshness), ذوق و سرزندگی (activation/enthusiasm/play), حضور و پیوند (felt connectedness), گشودگی و امید (acceptance/possibility), معمولی و بی‌موج (no dominant emotion), سنگینی (fatigue/distress), درهم (mixed/uncertain). All are equal and descriptive, not ranked or diagnostic. Historical labels remain tied to their original IDs, with old choice visible when editing a record; no automatic remapping of prior feelings.

## V1.8 — Eight distinct states
Split reduced physical energy / need for rest (خستگی و مکث) from emotional pressure / grief or concern (سنگینی و درگیری). The eight current choices form a balanced 2×4 grid; old combined label remains unchanged in past records. The categories are descriptive; multiple feelings can coexist, and درهم remains available.

## V2.0 — Atmospheric color palette
Four reusable airbrushed gradients: blush pink/peach (latest glimmer), orange with blue/pink haze (main dashboard hero), green/yellow (anchors), and light blue/lavender (moment count). Mood selection retains distinct colors and uses a companion hue for a soft atmospheric gradient. Neutral content/graphs stay clean and black buttons remain unchanged. Readable dark text on light zones; no color meaning of good/bad.


## Dashboard refinement — 31 Dec 2026
The dashboard removes the hero, redundant introductory heading, latest-moment card and anchors card. It retains counts, daily/monthly mood reports and the journal link; existing stored records and all capture fields remain intact. The atmospheric palette is intentionally retained in CSS for future screens and documented here as the reusable visual system.

```css
:root {
 --g-pink:radial-gradient(ellipse at 12% 92%,#F49BB8 0%,#F9C5D2 35%,transparent 74%),radial-gradient(ellipse at 100% 0%,#FFEDD7 0%,transparent 64%),linear-gradient(115deg,#FBE8EA,#FFFAF8);
 --g-orange:radial-gradient(ellipse at 10% 62%,#FFA55F 0%,#FFD5A2 34%,transparent 72%),radial-gradient(ellipse at 0% 5%,#BFD9EF 0%,transparent 58%),radial-gradient(ellipse at 28% 100%,#F3ADC3 0%,transparent 63%),linear-gradient(110deg,#FCEAD6,#FFF7E9 78%);
 --g-green:radial-gradient(ellipse at 8% 92%,#91CE72 0%,#C7E995 34%,transparent 75%),radial-gradient(ellipse at 28% 0%,#F8E88C 0%,transparent 69%),linear-gradient(120deg,#EDF5C4,#F9FAE9);
 --g-blue:radial-gradient(ellipse at 12% 92%,#95CEF1 0%,#C2E5F8 34%,transparent 73%),radial-gradient(ellipse at 25% 8%,#C9CCF4 0%,transparent 66%),linear-gradient(120deg,#E4F3FB,#FCFCFF)
}
```

## Latest composition — 31 Dec 2026
No separate Journal screen. Keep writing directly under the mood grid; archive only as a collapsed prior-notes control at the end of Awareness, with existing edit/delete and backup integrity. Both private and public versions are tested and deployed after each approved update.

## Capture confirmation — 31 Dec 2026
New entries require a chosen mood; written reflections remain optional. Confirmation replaces redirect/toast on successful capture: green gradient on the action, temporary lock, then smooth reset on the capture view. Historical text-only records remain editable.

## Unified time context — 31 Dec 2026
A single time selector above the mood cards (right now / today / tonight) replaces the duplicate selectors for mood and note. It defaults to right now. Today and tonight are period reflections, listed in daily/monthly reports but excluded from hourly bins. Actual save time, old entry IDs and unmodified legacy independent scopes remain intact.
