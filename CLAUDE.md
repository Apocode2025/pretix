# CLAUDE.md – pretix (Apotheken-Fork)

## Zweck
Fork von [pretix](https://github.com/pretix/pretix) (Ticketing/Anmeldung, AGPLv3) für die spätere **interne** Nutzung in einer Apotheke
(z. B. Terminbuchung/Anmeldung). Es können Gesundheitsdaten (Art. 9 DSGVO) anfallen → Datenschutz hat Vorrang vor allem anderen.

## Stack
- Python ≥ 3.11 (getestet: 3.13), Django 5.2, Celery, DRF; DB: SQLite (Dev/Tests) oder PostgreSQL (Produktion); optional Redis.
- Frontend: Node 22 / npm, Vite, SCSS (libsass); Übersetzungen via gettext.
- Code: `src/pretix/` (`base` = Modelle/Services, `control` = Backend, `presale` = Shop, `api`, `plugins`), Tests: `src/tests/`.

## Setup & Tests (in diesem Container verifiziert)
```bash
# im Repo-Root
python3 -m venv ../venv && ../venv/bin/pip install -q uv
../venv/bin/uv pip install --python ../venv/bin/python -e ".[dev]"
apt-get install -y gettext            # für compilemessages
source ../venv/bin/activate && cd src
python manage.py check
# schnelle Teilmenge (~15 s):
PRETIX_CONFIG_FILE=tests/ci_sqlite.cfg py.test -n 4 -p no:sugar -q tests/base/test_models.py tests/base/test_settings.py tests/test_startup.py
# datenschutzrelevante Tests (Shredder, Update-Check, Login):
PRETIX_CONFIG_FILE=tests/ci_sqlite.cfg py.test -n 4 -p no:sugar -q tests/base/test_shredders.py tests/base/test_updatecheck.py tests/control/test_auth.py
# volle Suite wie CI (lang, braucht vorher Frontend-Build):
make npminstall && make all
PRETIX_CONFIG_FILE=tests/ci_sqlite.cfg py.test -n 3 -p no:sugar tests --ignore=tests/e2e
```
- Viele Python-Tests laufen auch ohne Frontend-Build; `manage.py check` warnt dann nur über fehlendes Vite-Manifest.
- E2E-Tests (`tests/e2e`, Playwright) und `tests/concurrency_tests` brauchen PostgreSQL (`tests/ci_postgres.cfg`).
- Lint: `flake8` und `isort -c .` in `src/` (Konfig in `src/setup.cfg`, max. Zeilenlänge 160); JS: `npm run lint` (eslint).

## Code-Konventionen
- Upstream-Stil beibehalten: flake8/isort sauber, Lizenz-Header in neuen `.py`-Dateien wie in bestehenden Dateien.
- Texte immer übersetzbar (`gettext_lazy as _`), keine hartcodierten Strings in Templates.
- Mandantentrennung: Datenbankzugriffe in `django_scopes`-Scopes (`scope(organizer=...)`); in Tests `scopes_disabled()`.
- Erweiterungen bevorzugt als **Plugin** statt Upstream-Code zu ändern (erleichtert Rebase auf Upstream).
- Migrationen nur über `python manage.py makemigrations`, nie bestehende Migrationen ändern.

## Datenschutz-Regeln (verbindlich)
1. **Niemals echte Personen-, Patienten-, Kunden- oder Mitarbeiterdaten** anlegen, committen, in Tests, Fixtures, Screenshots,
   Logs oder Issues verwenden. Nur synthetische Testdaten (z. B. `max.mustermann@example.org`, Domains `example.org/.com`).
2. **Keine Secrets** (Passwörter, Tokens, API-Keys, `SECRET_KEY`, DSNs), keine echten Hostnamen/IPs ins Repo.
   Konfiguration gehört in `pretix.cfg` / `.env` außerhalb von Git (siehe `.gitignore`). Der Workflow
   `.github/workflows/secret-scan.yml` prüft jeden Push/PR mit gitleaks.
3. **Keine Issues, PRs oder Kommentare im Upstream-Projekt** (pretix/pretix). PRs nur an den Fork:
   `gh pr create --repo Apocode2025/pretix --base master` (ohne `--repo` zielt gh auf Upstream!).
4. Nicht direkt auf `master` pushen; immer über Branch + PR.
5. Keine Datenbank-Dumps, Exporte (CSV/XLSX/PDF), Rechnungen, Tickets oder Uploads aus echten Instanzen ins Repo oder in Chats.
6. Neue Features, die Personendaten verarbeiten: Datensparsamkeit, Löschbarkeit über den **Data Shredder**
   (`src/pretix/base/shredder.py`) sicherstellen und keine Personendaten in Log-Meldungen schreiben.
7. Keine neuen externen Dienste/CDNs/Skripte einbinden, ohne das hier zu dokumentieren.

### Nach-Hause-Telefonieren & externe Dienste – so abschalten
**Standardmäßig AKTIV:**
| Was | Wo im Code | Abschalten |
|---|---|---|
| Update-Check: täglicher `POST https://pretix.eu/.update_check/` (Installations-UUID, Version, Anzahl Events, Plugin-Liste) | `base/services/update_check.py` | Admin-Backend → Globale Einstellungen → Update-Check → „Update-Checks durchführen" deaktivieren (Setting `update_check_perform`; **keine** pretix.cfg-Option) |
| Wechselkurs-Abruf (EZB, Tschech. + Poln. Nationalbank), täglich, ohne Personendaten | `base/services/currencies.py` | `pretix.cfg`: `[pretix] ecb_rates=off` |
| Google-Pay-Erkennung im Kunden-Browser lädt `pay.google.com/gp/p/js/pay.js` (IP geht an Google) | `static/pretixpresale/js/walletdetection.js` | nur mit Stripe-Plugin aktiv; dort „Apple Pay/Google Pay prüfen" (`walletdetection`) abwählen – am besten Stripe gar nicht aktivieren |

**Standardmäßig AUS (nur bei Konfiguration aktiv) – so lassen bzw. bewusst entscheiden:**
- Sentry: nur mit `[sentry] dsn` (dann `send_default_pii=False` + Scrubber). Nicht setzen oder nur selbst gehostet.
- Geocoding (OpenCage/MapQuest) nur mit API-Key in globalen Einstellungen; Kartenkacheln nur mit `leaflet_tiles`.
- USt-ID-Prüfung (EU VIES, BZSt, CH UID, NO brreg) nur bei Reverse-Charge-Steuerregeln + USt-ID-Abfrage.
- Zahlungs-Plugins Stripe/PayPal laden Skripte von Drittanbietern (js.stripe.com, paypal.com) → nur nach DSFA aktivieren.
- Webhooks (senden Bestell-/Personendaten) und Kunden-SSO (OIDC) nur, wenn vom Veranstalter eingerichtet.
- GeoIP nutzt nur lokale MaxMind-Datei (`[geoip] path`), keine Netzwerkzugriffe.
- Keine Google Fonts, CDNs, Analytics oder Tracking im Kern gefunden; CSP erlaubt nur eigene Static/Media-Quellen.

### Datenschutzrelevante Defaults
- **Standard-Admin**: Migration legt `admin@localhost` / Passwort `admin` (Superuser) an → nach Installation sofort ändern
  bzw. ersetzen; 2FA erzwingen mit `[pretix] obligatory_2fa=staff` (oder `true`).
- **Debug**: `[django] debug` ist aus, außer bei `runserver`. In Produktion nie `debug=on` (zeigt Request-/Personendaten in Fehlerseiten).
- **Logging**: `data/logs/pretix.log` (+ Konsole), Level `INFO`. Login-/Origin-Warnungen und Session-Checks loggen
  **IP-Adressen** und Nutzer-IDs (`control/views/auth.py`, `helpers/security.py`) → Log-Rotation/-Löschfristen festlegen,
  `[pretix] loglevel` nicht auf `DEBUG`. Fehler-Mails an `[mail] admins` können Request-Daten enthalten.
- **Audit-Log** (`LogEntry`) und Bestell-/Antwortdaten liegen dauerhaft in der DB → Löschkonzept über Data Shredder.
- `SECRET_KEY` wird bei Fehlen automatisch erzeugt und in `data/.secret` gespeichert (nicht committen).
- `ALLOWED_HOSTS = ['*']` → Host-Prüfung im Reverse-Proxy erzwingen; `[pretix] url` korrekt setzen.
- Mail-Default `localhost:25` **ohne TLS** → in Produktion `[mail] tls=on` oder `ssl=on`.
- `[pretix] password_reset` ist an (per Mail), `registration` aus – für internen Einsatz so belassen oder Reset abschalten.
