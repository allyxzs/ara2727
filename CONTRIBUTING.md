# Contributing to ARA 2727 — Wildlife Chronicler · Felines

Thank you for helping chroniclers tell accurate, moving stories about wild felines. This project is a single local-first page (`index.html`) with searchable facts, a quiz, favorites, and an observations notebook. There is no build step, no framework, and no server: open `index.html` in a browser and it works, including offline after the first load.

## Ground rules

- **Local-first, always.** Favorites, notes, and language choice live only in the visitor's browser (`ara2727:` storage keys). Do not add analytics, trackers, remote fonts, CDNs, accounts, or any network call. If a feature cannot work offline from a plain file in a hide or on a boat, it does not belong here.
- **Trilingual parity (EN/PT/ES).** Every user-visible string, fact card, quiz question, README, and guide section must exist in English, Portuguese, and Spanish with the same meaning. A pull request that adds English-only text will be asked to add the PT and ES versions before merge; check species names carefully (jaguar/onça-pintada/jaguar, ocelot/jaguatirica/ocelote, margay/gato-maracajá/margay) so a translation never turns one cat into another.
- **Accuracy and ethics over spectacle.** Behavior, diet, and conservation claims need a trustworthy source (a field guide, IUCN assessment, or peer-reviewed paper) named in the pull request. Never publish precise den or kill locations, and never suggest baiting, call playback, staging, or harassing a wild felid for a story or photo.
- **Small, focused changes.** One topic per pull request, with a clear title. Keep the page dependency-free and readable; prefer plain HTML, CSS, and JavaScript already used in the file.

## Running the tests

You need Node.js 20 or newer. From the repository root:

```sh
node tests/run.mjs
```

The suite checks that the page, the three READMEs, the banner, and the trilingual strings are present and consistent. It must pass before and after your change; the same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request. If you add a fact card or quiz item, extend the i18n parity checks rather than weakening them.

## Workflow

1. Fork and branch from `main`.
2. Make your change in all three languages where text is involved.
3. Run `node tests/run.mjs` and open `index.html` locally; test search, favorites, the quiz, and the notebook with the network disabled.
4. Update `CHANGELOG.md` under an "Unreleased" heading.
5. Open the pull request describing what changed, why, and your sources for any natural-history claim.

## Reporting problems

Open an issue with your browser, language setting, and the exact steps to reproduce. For a wrong species fact or a mistranslated name, cite the better source — corrections from field experience are especially welcome.

## Português (resumo)

Obrigado por ajudar cronistas a contar histórias precisas sobre felinos silvestres. O projeto é uma única página local-first, sem build nem servidor. Regras: nada de analytics, CDNs ou chamadas de rede; paridade trilíngue EN/PT/ES em todo texto visível; precisão e ética acima do espetáculo, sem divulgar locais sensíveis nem atrair felinos com isca ou playback. Antes de enviar, rode `node tests/run.mjs` (Node 20+) e teste a página offline.

## Español (resumen)

Gracias por ayudar a cronistas a contar historias precisas sobre felinos silvestres. El proyecto es una sola página local-first, sin compilación ni servidor. Reglas: nada de analíticas, CDN ni llamadas de red; paridad trilingüe EN/PT/ES en todo texto visible; precisión y ética sobre el espectáculo, sin publicar lugares sensibles ni atraer felinos con cebo o reproducción de llamadas. Antes de enviar, ejecuta `node tests/run.mjs` (Node 20+) y prueba la página sin conexión.
