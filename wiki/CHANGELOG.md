# Changelog

- 2026-12-05 · 0.1.1 released as tag `v0.1.1` with a GitHub release and the API reference attached; the registry serves `@chrismichaelps/pudu-lang-docgen@0.1.1` · risk low · [[handoffs/2026-12-05-pudu-0-1-4]]
- 2026-12-05 · Pudu 0.1.4 compatibility: `Serve.respond` passes `answered.body` by value to the `Bytes` `concat` method, matching its parameter and keeping the HEAD path body-free; CI pinned to 0.1.4; prepared 0.1.1 with check, fmt, lint, 16 suites (501 assertions), `pudu doc`, `pudu api`, and the sample site build clean · risk low · [[src/PuduLangDocgen/Serve]] · [[handoffs/2026-12-05-pudu-0-1-4]]
- 2026-09-29 · governance and shared publishing vocabulary · risk low · [[architecture/_MOC]] · [[src/PuduLangDocgen]]
- 2026-09-29 · layered documentation pipeline: Markdown with extensions, Pudu API and HTTP API reference, navigation, references, theme, search, sitemap, configuration, incremental publishing, preview server, and command line · risk medium · [[architecture/CAPABILITIES]]
- 2026-09-30 · reference services (`xrefService`), `_disableFooter`, key-ordered sorting, export Markdown without empty summaries, lexer and export suites, complete module, test, and tool mirrors; mutation testing moves out of CI · risk low · [[architecture/CAPABILITIES]] · [[tools/Mutate]]
- 2026-09-30 · landing pages (`YamlMime:Landing`), footer links and copyright from metadata, navbar toggle and visible site name on small screens; the website home becomes a landing page · risk low · [[src/PuduLangDocgen/Site/Landing]]
- 2026-09-30 · 0.1.0 released; `robots.txt` beside the sitemap, README and security policy for the released package, CI on `actions/checkout@v5` · risk low · [[src/PuduLangDocgen/Site/Sitemap]] · [[handoffs/2026-09-29-docgen]]
- 2026-09-30 · catalog pages as registry-style lists with `defaults` and checked source-path links; website catalogs list real packages without repeated facts · risk low · [[src/PuduLangDocgen/Site/Gallery]]

## Referenced by

[[handoffs/2026-12-05-pudu-0-1-4]]
