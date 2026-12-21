# Contributing to ARA 2875 — Historian · Old Trades

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history & heritage agent. Contributions of trade histories, source lists, glossaries, translations and accessibility fixes are all welcome.

## Ground rules
- **Local-first:** `index.html` must keep working offline from a plain file open, with no build step, no tracking and no network calls. User notes stay in local browser storage.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. If you add or change a string, update all three languages in the same change; never leave a fallback in another language.
- **Evidence:** historical claims should cite a source type (guild ordinance, directory, inventory, photograph, oral history) and be marked documented, inferred or speculative.
- **Small, focused commits:** one logical change per commit with a clear imperative message.

## Develop and test
1. Open `index.html` in a browser and try all three languages.
2. Run the test suite before and after your change:

   ```sh
   node tests/run.mjs
   ```

3. The tests check required files, the three language versions, the banner and the changelog. CI runs the same command on every push and pull request.
4. If you touch `docs/guide.md` or `examples/scenarios.md`, keep the EN/PT/ES sections in parity as well.

## Pull requests
Describe what changed, which languages were updated, and paste the `node tests/run.mjs` output. Screenshots in each language help reviewers verify i18n parity quickly.

## Português
Contribuições são bem-vindas: histórias de ofícios, fontes, glossários, traduções e acessibilidade. Mantenha o projeto local-first (sem build, sem rastreamento, funciona offline), atualize EN/PT/ES juntos e execute `node tests/run.mjs` antes de enviar.

## Español
Las contribuciones son bienvenidas: historias de oficios, fuentes, glosarios, traducciones y accesibilidad. Mantén el proyecto local-first (sin compilación, sin rastreo, funciona sin conexión), actualiza EN/PT/ES juntos y ejecuta `node tests/run.mjs` antes de enviar.
