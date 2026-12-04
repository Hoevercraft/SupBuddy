# CLAUDE.md – SupBuddy

## Kontext
- Owner: Jan (Hoevercraft). Kommunikation auf Deutsch.
- Schwesterprojekt: veloai (gleiche Grundidee: statische Web-App auf GitHub Pages, von Claude selbst testbar).
- Ziel: zuerst Web (PWA), später iOS/Android per Capacitor aus derselben Codebasis.

## Stack
- Vite + TypeScript (strict), kein UI-Framework bisher.
- vite-plugin-pwa (Manifest + Service Worker, autoUpdate).
- Playwright für Tests, Projekte `mobile` (Pixel 7) und `desktop`.

## Arbeitsweise
- Vor jedem Commit: `npm run build` und `npm test` müssen grün sein.
- Neue Features bekommen mindestens einen Playwright-Test.
- Features über Branch + Pull Request; `main` deployt automatisch.
- Keine Browser-APIs nutzen, die in einer Capacitor-WebView fehlen, ohne Fallback.
- Keine geheimen Schlüssel im Code (Repo ist öffentlich). Externe Dienste bevorzugt keyless.
  Ausnahme Supabase: URL + publishable key sind öffentlich (stehen in `src/backend.ts`), die Sicherheit
  liegt in `supabase/schema.sql` (Tabelle nicht veröffentlicht, nur geprüfte Funktionen). Secret-/service_role-Key und
  DB-Passwort NIE ins Repo. Schema-Änderungen: SQL-Datei anpassen, Jan führt sie im Supabase SQL Editor aus.
- Tests sprechen nie den echten Supabase-Dienst an (`navigator.webdriver` → Attrappe aus `tests/helpers.ts`).
- Pfade relativ zu `import.meta.env.BASE_URL` bauen, nie hart `/SupBuddy/`.

## Struktur
- Zweck: Fans planen, wo und wann sie ihre Athleten (Rad, Lauf, Triathlon) an der Strecke anfeuern. Live: https://hoevercraft.github.io/SupBuddy/
- `src/main.ts` Einstieg; Logik (`plan.ts`, `schedule.ts`, `gpx.ts`, `transit.ts`, `live.ts` …) getrennt von UI-Dateien `*-ui.ts`.
- `src/backend.ts` + `supabase/schema.sql`: geteilte Sichtungen/Live-Positionen. `src/vendor/`: fremder Code (QR), nicht umbauen.
- `tests/*.spec.ts` + `tests/fixtures/` (GPX-Strecken, Transitous-Antwort); gemeinsame Attrappen in `tests/helpers.ts`.
- `.github/workflows/deploy.yml`: Tests auf jedem Push/PR, Deploy auf Pages nur von `main`.
  `keepalive.yml`: täglicher Supabase-Ping; Workflow bewusst nicht selbst reaktivieren.

## Befehle
- `npm run dev`, `npm run build` (inkl. `tsc --noEmit`), `npm run typecheck`, `npm run preview`
- `npm test`; einmalig `npm run test:install` (Chromium + WebKit)
- `node scripts/make-icons.mjs` (App-Icons in `public/`)
- Kein Linter/Formatter konfiguriert.

## Git
- Branches: `feature/…`, `fix/…`, `chore/…`, `docs/…`, `test/…` (deutsche Kurznamen), Merge per PR.
- Commit-Messages deutsch, Form „Bereich: was geändert“ (z. B. „Keep-alive: …“, „Stufe 5a: …“).
- Version in `package.json` bei Stufen-Releases anheben.
- Secrets (Tokens, API-Keys, Passwörter, `.env`) nie committen; ein globaler gitleaks-pre-commit-Hook blockiert sie.
  Den Hook nie mit `--no-verify` umgehen; bei einem Fehlalarm Jan fragen.
- `.gitleaksignore` enthält nur die Fingerprints des öffentlichen Supabase Publishable Keys (`sb_publishable_…`).
  Neue Fundstellen dieses Keys dort ergänzen (Fingerprint aus `gitleaks git . --report-format json`);
  Secret-/service_role-Keys nie ins Repo und nie in die Ignore-Liste.
