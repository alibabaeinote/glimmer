# UX contracts
## User paths
Capture opens first → choose one shared time context (right now / today / tonight) → choose required mood → optionally write moment/anchor/context → validate → save atomically → same button confirms green → capture resets after 1.7 seconds. New capture requires one mood, scope defaults to now, and no orphan detail. Save errors preserve current inputs. Clear a mood by touching the same tile again. Existing note edits preserve original id, timestamp and kind.
Dashboard → read actual recorded counts, local-day timeline, month calendar and mood frequency; no sentiment score. Whole-day and evening moods aren't assigned to a specific hourly cell, though actual save time is retained.
Awareness → collapsed prior notes → all/moments/anchors/moods → search text and mood → edit or explicitly confirm delete. Settings → export or merge valid backup without overwriting existing ids.

## Interaction/appearance
Use ../DESIGN-SYSTEM.md. Header stays visually stable; balance oscillation is decorative and respects device reduced motion. All controls have meaningful labels/state; color alone is insufficient. Cards retain size in selected state. No shaming copy, coercive notifications, badges, or required gratitude. RTL fields, native local time, Persian date. A single shared scope is above the mood grid, defaults to now, and applies to mood and moment. Legacy independent scopes are retained on edit unless the selector is explicitly changed; in-life is only for historical moments.

## Edge cases
No entries: honest quiet empty state. Two fields: save two records and one mood. Invalid backup: no storage write. Storage failure: clear error and retain input; don't show success. Midnight between open and save: use actual click time. Older category: preserve ID/label and allow editing. Clock reflects device settings; no invented timezone. Reduced motion: no nonessential movement. Mobile nav respects safe area and bottom padding. All sample content in design system is fictitious.
