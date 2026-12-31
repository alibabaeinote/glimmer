# Glimmer · روزنه
A simple Persian-first, local-first journal for noticing moments, life anchors and feelings, without ranking them.

**تمرین دیدن، نه قضاوت.** نه امتیاز، نه شتاب به سوی حال خوب؛ یک لحظه برای دیدن چیزهایی که ارزش دارند.

## Try it
[Open the live public app](https://glimmer.alibabaeinote.chatgpt.site) | [Design system](https://glimmer.alibabaeinote.chatgpt.site/design-system.html)

This public beta stores entries only in your current browser; the source repository contains no journal data. Your notes are not synced or encrypted by the app. Export a backup from Settings and keep it safe. Not a clinical tool or emergency service.

## Development
- Open dist/index.html on a static server (e.g. python -m http.server 8080 --directory dist).
- node test.cjs — functional checks.
- node build-design-system.cjs — regenerate the visual library at dist/design-system.html.
- Product, UX, architecture, domain, privacy, QA, decisions and roadmap: [docs/README.md](docs/README.md).
- [Design System](DESIGN-SYSTEM.md) is the behavior and visual reference for future UI work.
- No backend, dependencies, API keys or analytics. Future accounts are not implemented.

Credits: Estedad variable font (SIL Open Font License; see dist/ESTEDAD-LICENSE.txt), Lucide navigation icons (ISC; notice embedded in HTML). Other project source is available to inspect; no additional license is implied here.
