# Domain vocabulary and data contract
- Journal: a collection of entries in one browser origin/owner.
- Entry: one stable id, kind moment/asset/mood, scope (moment Right now/Today/Tonight; historical In life; asset In life), title, detail, at (ISO 8601 actual capture timestamp), createdAt (original creation timestamp), mood (nullable ID), moodScope (now/day/null). Previous records without moodScope are interpreted as moment-level records, not silently rewritten.
- Moment: a noticed event/experience; title required. Anchor/asset: something valuable in life; title required. Mood entry: mood required, no title required.
- Mood IDs: lightness, zest, presence, openness, still, pause, strain, mixed. Preserve previously supported IDs; never merge categories in historical records.
- Day reflection: a whole-day label; appears in daily/monthly record list, not an hourly bin. Time in at remains source of capture day.
- Scope: user meaning for moment, independent of actual capture timestamp; not a timestamp override.
- One atomic capture can create two entries; exactly one bears the selected mood; no mood doubling. Edit preserves original id/kind/at/createdAt. Deletion explicitly removes selected entry.
- Backup: {version:1,exportedAt,entries}; strict valid record shape and known IDs; merge by id, existing wins; reject invalid files, no silent destructive import. Current max file size 5 MB and text limits title 400/detail 1200.
- Local store key glimmer-journal-v1. Never rename casually. Tests must cover legacy and round trips. Future record schema changes require migration plan and rollback, not ad hoc rewrite.
