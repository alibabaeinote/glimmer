# Decision record
Dates: 31 Dec 2026, decisions consolidated from prototype iteration.
- D01 · Local-first: static browser-only data initially, simpler and privacy-friendly; drawbacks no cross-device sync and risk storage loss. Future accounts explicit opt-in.
- D02 · Two views: روشنایی‌ها is the capture form and home; آگاهی is reports. Notes accessible through either. Removed redundant hero, latest and anchor cards from reports; preserve records and palette.
- D03 · Eight equal mood families; no score, no binary positive/negative ranking. Legacy IDs remain.
- D04 · Current or whole-day mood context: saved at click; whole-day record not an hourly point. Moment scope now default; Today/Tonight alternatives; remove In life for fresh moments only.
- D05 · Combined fields: one or two entries written atomically; mood attached once; no forced text.
- D06 · Visual baseline: light soft gradients, generous rounded cards, Estedad (OFL) in public build, dark controls, RTL, professional rounded Lucide navigation icons. Public build only uses properly licensed assets; the public font is Estedad.
- D07 · Stable header: continuous subtle seesaw balance; mood tile animation unique; fixed faint border; selected icon white; honor reduced motion.
- D08 · Documentation: source, product, domain, visual/interaction, architecture/privacy, tests and roadmap all independently maintained. A visual reference is generated from live style code.
- D09 · Public release: fresh public origin/repo; empty on first visit, no private records or private-only assets. Public build without custom domain for now.

- D10 · Remove standalone Journal view and capture shortcut. Notes are written below the mood picker, and past entries remain recoverable/editable in a collapsed disclosure inside Awareness. Data schema and backups unchanged.

- D11 · Move the two navigation tabs above content; text only. The primary capture action «ثبت این لحظه» is fixed at the bottom on capture only, no duplicate CTA. Remove standalone notes shortcut from home.

- D12 · New capture requires one mood plus selected time context (default now), text remains optional. On successful commit the CTA briefly locks and becomes green; stay in capture and reset after 1.7s. Existing no-mood historical entries remain editable. No duplicate submit during confirmation.

- D13 · One capture-time selector (Right now / Today / Tonight), default now; shared mood and moment context. Day and night are not hourly points. Keep historical independent scopes and timestamps on edit unless the selector is explicitly changed; backup preserves night. Supersedes D04 separate selection.
