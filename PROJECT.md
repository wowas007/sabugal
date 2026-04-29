# sabugal.de — Hinweisseite

**Domain:** [sabugal.de](https://sabugal.de/)
**Funktion:** Reine Hinweisseite. Die Domain wird für E-Mail genutzt; es gibt keine inhaltliche Web-Präsenz.

## Architektur-Hintergrund
sabugal.de ist die E-Mail-Domain von Wolfgangs Frau und gehört nicht zur Privat-Sphäre von wolfgang-schmidt.eu. Die Web-Seite ist deshalb komplett eigenständig (separates Repo, separate Custom Domain) und enthält bewusst weder Tracking noch Impressum noch Datenschutzerklärung.

## Inhalt
- `index.html` — Single-Page mit Sprachumschalter DE/ES
- `CNAME` — `sabugal.de`
- `fonts/` — Albert Sans 300/400/600 (lokal)

## Begründung kein Impressum / Datenschutz
- **§ 5 DDG:** keine geschäftsmäßige, gegen Entgelt angebotene Tätigkeit, keine journalistisch-redaktionellen Inhalte, keine Werbung → keine Anbieterkennzeichnungspflicht.
- **§ 19 MStV:** kein journalistisch-redaktionelles Angebot.
- **DSGVO:** keine Verarbeitung personenbezogener Daten (kein Tracking, keine Cookies, kein Formular). GitHub-Pages-Logfiles fallen unter berechtigtes Interesse des Hosters und werden ausschließlich von GitHub verarbeitet.

Sollte sich die Nutzung der Seite ändern (Werbung, geschäftliche Inhalte, Verlinkung mit Berufstätigkeit), müssten Impressum und Datenschutzerklärung nachgezogen werden.

## Design
Hell und minimalistisch (analog wwsadvisory.com): `#fafafa` Hintergrund, Albert Sans, zentrierter Inhalt mit großem `sabugal.de`-Schriftzug und kurzem Hinweistext. Sprachumschalter DE/ES oben rechts.

## Hosting
- GitHub Pages (Repo `wowas007/sabugal`)
- Custom Domain: sabugal.de
- DNS: STRATO (Registrar) — A-Records 185.199.108–111.153, CNAME www → wowas007.github.io

## Setup-Hinweis
Vor dem Live-Gang muss in der STRATO-DNS-Verwaltung umgestellt werden:
- A-Records 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 für Apex
- CNAME www → wowas007.github.io
- Alte Apache-Weiterleitung (301 → wolfgang-schmidt.eu/sabugal/) aus STRATO-Webhosting entfernen
