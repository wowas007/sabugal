# sabugal

Statische Landingpage für die Domain **sabugal.de**.

Die Domain wird ausschließlich für E-Mail-Kommunikation genutzt. Die Webseite ist ein eleganter Hinweis (DE/ES) für Besucher, die die Domain im Browser aufrufen.

## Stack

- Statisches HTML, eine Datei (`index.html`)
- Schriftarten via Google Fonts: Fraunces (Serif), JetBrains Mono (Monospace)
- Hosting: GitHub Pages
- Custom Domain: sabugal.de (DNS bei Strato)

## Deployment

Push auf `main` → GitHub Pages deployt automatisch. Die `CNAME`-Datei sorgt dafür, dass `sabugal.de` als Custom Domain bestehen bleibt.

## DNS bei Strato

Damit die Seite über GitHub Pages ausgeliefert wird, müssen folgende DNS-Records bei Strato gesetzt sein:

A-Records für `sabugal.de`:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

CNAME für `www.sabugal.de`:

```
wowas007.github.io
```

## Versionen

- v1 (29.04.2026): Albert Sans, hell-minimalistisch, mit DE/ES-Sprachenumschalter
- v2 (03.05.2026): Fraunces / JetBrains Mono, warmes Cremebeige, Terrakotta-Akzent, beide Sprachen gleichzeitig sichtbar; eleganter "Briefbogen-Look"
