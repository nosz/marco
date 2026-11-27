# Marco Calabrese – Der Italoschwabe

Version 1.1.0 · Stand 27.11.2026

## Änderungsprotokoll

- 1.1.0 (27.11.2026): Italienisch als dritte Sprache (?lang=it), Facebook-Link auf öffentliche Personensuche.
- 1.0.3 (27.11.2026): Titelfeld Bildband sichtbar, Cover Sizilianisches Herz oben bündig.
- 1.0.2 (27.11.2026): Porträt im Kopfbereich auf Desktop in richtiger Höhe.
- 1.0.1 (27.11.2026): Kopfzeile und Autoren-Knopf für schmale Handys (320 px) angepasst.
- 1.0.0 (27.11.2026): erste Fassung.

![Vorschau](preview-de.jpg)

Live: https://nosz.github.io/marco-calabrese/ (geplante Adresse, vor dem Hochladen bestätigen)

## Inhalt

Autoren-Homepage von Marco Calabrese (Buchmarke „Der Italoschwabe“), eine Seite mit diesen Abschnitten:

| Abschnitt | Inhalt |
|---|---|
| Start | Name, Marke, Kurzvorstellung, Porträt, Knopf zu Amazon |
| Über mich | Vorstellung (Baujahr 1977, Weinsberg bei Heilbronn), Foto-Collage, drei Kennzahlen |
| Buch | „Zwischen Meer und Abgrund“: Cover, Beschreibung, aufklappbarer Klappentext, Formate, Amazon-Link |
| Demnächst | „Sizilianisches Herz – Wo Wärme auf Distanz trifft“ und der Bildband „Azurblau und Sandstein“ |
| Privat | Meer, gesunde Ernährung, Pasta |
| Kontakt | TikTok, Instagram, Facebook |

## Bedienung

- Sprache Deutsch/Englisch/Italienisch oben rechts, auch per Adresse `?lang=de`, `?lang=en` oder `?lang=it`. Die Auswahl wird im Browser gemerkt. Die englische und italienische Übersetzung ist nicht von Muttersprachlern geprüft. Buchtitel bleiben deutsch.
- Auf dem Handy öffnet der Menü-Knopf (drei Striche) alle Menüpunkte.

## Technik

Eine Datei (`index.html`), keine Bibliotheken, keine externen Schriften, kein Tracking, keine Cookies. Nur `localStorage` für die gewählte Sprache. UTF-8.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die Homepage |
| `portrait.jpg` | Porträt im Kopfbereich |
| `portrait-cap.jpg` | zweites Porträt (mit Kappe), derzeit nicht eingebunden, als Reserve |
| `collage.jpg` | Foto-Collage „Lebensreise“ |
| `cover-meer.jpg` | Cover „Zwischen Meer und Abgrund“ |
| `cover-herz.jpg` | Cover „Sizilianisches Herz“ |
| `preview-de.jpg` | Link-Vorschau (1200 × 630) für WhatsApp, LinkedIn, Facebook |
| `favicon.svg` | Symbol im Browser-Tab |
| `.nojekyll` | GitHub Pages ohne Jekyll ausliefern |

## Veröffentlichen auf GitHub Pages

1. Neues Repository `marco-calabrese` anlegen und alle Dateien aus diesem Ordner hochladen (auf einer Ebene, ohne Unterordner).
2. Settings → Pages → „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → Save.
3. Nach ein bis zwei Minuten ist die Seite unter der Live-Adresse erreichbar.
4. Link-Vorschau auffrischen: LinkedIn Post Inspector und Facebook Sharing Debugger aufrufen und die Adresse neu einlesen. WhatsApp zeigt die neue Vorschau erst nach Ablauf seines Zwischenspeichers.

Ändert sich die Adresse, müssen `canonical`, `og:url`, `og:image` und `twitter:image` in `index.html` angepasst werden.

## Offene Punkte

- Instagram, TikTok und Facebook verlinken derzeit auf eine Suche nach dem Namen (Facebook: öffentliche Personensuche). Mit den genauen Profil-Adressen ersetzen.
- Die Link-Vorschau in sozialen Netzwerken ist immer deutsch (Netzwerke führen kein JavaScript aus).
- Impressum und Datenschutzerklärung fehlen noch (in Deutschland für eine Autorenseite in der Regel erforderlich).

---

## English

Author homepage of Marco Calabrese (“Der Italoschwabe”). Single `index.html`, no libraries, no external fonts, no tracking. German/English/Italian switch via the header or `?lang=de|en|it`. Publish via GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
