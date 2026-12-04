# Routinio – Webshop (Grundgerüst, Editorial-Design)

Statischer Webshop für einen fiktiven Gewohnheitstracker, erstellt für die Übung „Daten- und Informatikrecht“. Technik, Gestaltung und Shop-Funktionen sind fertig. **Alle Inhalte, die LVA-Stoff sind, fehlen absichtlich.** Auf der Website sind sie als gelbe, gestrichelte Kästen („Selbst ausfüllen: …“) oder als `[Platzhalter]` sichtbar.

## Was fertig ist (mit KI erstellt)

- HTML-Struktur aller Seiten, Navigation, Fußbereich
- Gestaltung (`assets/css/style.css`): Farben, Schriften, Layout, mobile Ansicht
- Shop-Logik (`assets/js/main.js`): Warenkorb, Kasse mit Fehlerprüfung, Kontaktformular, Newsletter-Formular, Cookie-Banner (Technik), Abhak-Demo, sanftes Einblenden beim Scrollen
- Werbetexte: Startseite, Preise, „Über uns“ (Geschichte, Team)
- Medien in `assets/` (KI-generiert, siehe `medien.html` → Spalte „Herkunft“; Skript in `_entstehung/`)

## Was du selbst schreiben musst

| Datei | Was fehlt |
|---|---|
| `barrierefreiheit.html` | gesamte Erklärung + eigene Tests |
| `medien.html` | Spalten „Urheber:in“ und „Lizenz“, alle Textabschnitte |
| `ueber-uns.html` | Markenformen benennen und erklären, Nizza-Klassen, Kollisionsprüfung, Recherche-Protokoll |
| `lizenz.html` | gesamter Text |
| `datenschutz.html` | gesamter Text (die Fakten, welche Daten die Seite technisch abfragt, stehen in den Kästen) |
| `impressum.html` | gesamter Text |
| `index.html` | Einwilligungstext Newsletter |
| `shop.html` | 3 FAQ-Antworten (Kündigung, Rücktritt, Daten) |
| `warenkorb.html` | Hinweis- und Zustimmungstext zu digitalen Inhalten |
| alle Seiten | Infotext im Cookie-Banner (in jeder HTML-Datei oben im `<section id="consent">`) |
| `README.md` | Aufgabe 0 (unten) |

Alle Stellen findest du, wenn du in den Dateien nach `todo` und `placeholder` suchst. **Vor der Abgabe müssen alle davon weg** (auch die CSS-Klassen `.todo` und `.placeholder` am Ende von `style.css` kannst du dann löschen).

## Aufgabe 0 – Vorbereitung

_Selbst ausfüllen: Produkt (Funktionen, Zielgruppe), Unternehmen (Name, Standort, Mitarbeitende), Geschäftsmodell._

Was die Website bisher annimmt (frei änderbar):
- Produkt „Routinio“: Gewohnheitstracker mit Tagesansicht, Serien (Streaks), Joker-Tagen, Statistik, Erinnerungen, Sync
- Produkte: Free 0 € (bis 5 Gewohnheiten), Plus 3,99 €/Monat oder 29,99 €/Jahr, Lifetime 59 € einmalig (Version 2.x, ohne Cloud), Challenge-Paket „30 Tage Fokus“ 4,99 €
- Firma: Routinio GmbH, Beispielgasse 7/3, 1040 Wien, hallo@routinio.example, +43 1 000 00 00, gegründet 2025, 6 Mitarbeitende (Namen siehe „Über uns“)

Sprache: Die Website siezt durchgehend; Werbesprüche sind ohne Anrede formuliert. Die Rechtstexte daher ebenfalls in der Sie-Form schreiben.

## Technische Barrierefreiheit (zum Nachprüfen, nicht abschreiben)

Im Code umgesetzt: `lang="de"`, Landmarken (header/nav/main/footer), ein `h1` pro Seite, „Zum Inhalt springen“-Link, sichtbarer Fokusrahmen (auf dunklen Flächen hellgrün), Kopfbereich nicht fixiert und Cookie-Banner im Seitenfluss (nichts verdeckt den Fokus), Kontraste per Formel berechnet, Schaltflächen ≥ 24 px, Formulare mit `label`, `autocomplete`, Fehlerübersicht mit Fokus und Links zu den Feldern, Statusmeldungen über `role="status"`, Alternativtexte, Untertitel (`.vtt`) und Textbeschreibung für das Video, kein Autoplay, `prefers-reduced-motion`, Darstellung bis 320 px Breite.

Selbst testen: WAVE, axe DevTools, Lighthouse, nur Tastatur, Screenreader (NVDA/VoiceOver), Zoom 200 %.

## Veröffentlichen mit GitHub Pages

1. Öffentliches Repository anlegen, z. B. `routinio`.
2. Inhalt dieses Ordners hochladen, sodass `index.html` im Hauptverzeichnis liegt.
3. **Settings → Pages**: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Nach 1–2 Minuten erreichbar unter `https://<benutzername>.github.io/routinio/`.

Design: inspiriert vom cleanen Editorial-Stil von Agenturseiten wie Metalab (viel Weißraum, große Schrift, Handy-Ansichten auf Farbflächen). Bewusst **nicht** übernommen wurden die Kennzeichen der App „Atoms“ (gelber Hintergrund, schwebende Atome) – das wäre bei einem Konkurrenzprodukt markenrechtlich heikel.

Der Ordner `_entstehung/` wird von GitHub Pages nicht veröffentlicht, liegt aber im Repository.
