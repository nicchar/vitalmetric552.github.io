# WellANNI Blog – Mini-Website für vitalmetric552

Eine kleine, "clean girl"-inspirierte Wellness-Website zum Thema Gesundheit, Vitamine, Mineralstoffe – mit Amazon-Affiliate-Links, Pinterest-Anbindung und Verweisen auf die WellANNI App. Komplett statisch (nur HTML/CSS/JS), kein Build-Prozess nötig – perfekt für GitHub Pages.

## Was ist enthalten?

- `index.html` – Startseite mit Themenübersicht, App-Vorstellung (WellANNI) und Pinterest-CTA
- `artikel/` – 4 Blogartikel (Vitamine, Mineralstoffe, Clean Girl Routine, Nahrungsergänzung 101)
- `impressum.html`, `datenschutz.html` – Rechtstexte (Vorlage, siehe unten!)
- `assets/css/style.css` – gesamtes Design (Farben, Schrift, Layout)
- `assets/js/config.js` – **zentrale Stelle** für deine Amazon-Tracking-ID, App-Link, Pinterest-Link etc.
- `assets/fonts/` – lokal eingebundene Schriftarten (kein Google-Fonts-Tracking)
- `404.html`, `robots.txt`, `sitemap.xml` – für eine saubere GitHub-Pages-Auslieferung & SEO

## Schritt 1: Repository auf GitHub anlegen

Damit die Website direkt unter `https://vitalmetric552.github.io/` erreichbar ist (ohne zusätzlichen Pfad), **muss das Repository exakt so heißen**:

```
vitalmetric552.github.io
```

So geht's:

1. Auf [github.com](https://github.com) einloggen (mit dem Account `vitalmetric552`).
2. Oben rechts auf **+** → **New repository** klicken.
3. Repository-Name: `vitalmetric552.github.io` (genau so, klein geschrieben).
4. Sichtbarkeit: **Public** (Pflicht für kostenlose GitHub Pages).
5. Nichts weiter ankreuzen (kein README, keine .gitignore) → **Create repository**.

## Schritt 2: Dateien hochladen (kein Git-Wissen nötig)

1. Im neuen, leeren Repository auf **"uploading an existing file"** klicken (oder **Add file → Upload files**).
2. Alle Dateien und Ordner aus diesem Projekt per Drag & Drop hochladen (die komplette Ordnerstruktur: `index.html`, `impressum.html`, `datenschutz.html`, `404.html`, `robots.txt`, `sitemap.xml` sowie die Ordner `artikel/` und `assets/` mitsamt Unterordnern).
   - Tipp: Du kannst den ganzen entpackten Ordnerinhalt auf einmal in das Upload-Fenster ziehen, GitHub behält die Ordnerstruktur bei.
3. Unten einen Commit-Kommentar eintragen, z. B. "Erste Version der Website", dann **Commit changes**.

## Schritt 3: GitHub Pages aktivieren

1. Im Repository oben auf **Settings** klicken.
2. Im linken Menü auf **Pages** klicken.
3. Bei **Build and deployment → Source** die Option **Deploy from a branch** wählen.
4. Branch: **main**, Ordner: **/ (root)** → **Save**.
5. Nach ca. 1–2 Minuten ist die Seite live unter: `https://vitalmetric552.github.io/`

## Schritt 4: Deine Angaben eintragen (wichtig!)

Öffne **`assets/js/config.js`** im Repository (Stift-Symbol zum Bearbeiten direkt auf GitHub) und prüfe/ergänze:

- `amazonTag` – ist bereits mit `vitalmetric55-21` befüllt. Bitte kurz gegenchecken, ob das exakt deine Tracking-ID aus dem Amazon-PartnerNet-Konto ist.
- `appLink` – sobald WellANNI im App Store / Play Store verfügbar ist, hier den echten Link eintragen (aktuell zeigt der Button vorläufig auf den App-Bereich der eigenen Seite).
- `testerLink` – sobald du einen Beta-/Tester-Link hast (z. B. TestFlight oder ein Anmeldeformular), hier eintragen.
- `pinterestLink` – ist bereits mit deinem Profil `vitalmetric552` befüllt.
- `contactEmail` – bitte durch deine echte Kontakt-E-Mail ersetzen (wird automatisch in Impressum & Datenschutz eingesetzt).

**Wichtig:** Öffne außerdem `impressum.html` und `datenschutz.html` und ersetze die Platzhalter in eckigen Klammern (`[Vorname Nachname]`, `[Straße Hausnummer]`, `[PLZ Ort]`) durch deine echten Daten. Das Impressum ist in Deutschland Pflicht, sobald eine Seite geschäftsmäßig betrieben wird – und das ist bei Affiliate-Links der Fall. Diese Vorlage ersetzt keine Rechtsberatung; lass sie im Zweifel z. B. mit einem Generator wie [eRecht24](https://www.e-recht24.de) oder einer Anwältin/einem Anwalt gegenprüfen.

## Schritt 5: Amazon-Partnerprogramm

Falls noch nicht geschehen: Melde dich beim [Amazon-PartnerNet](https://partnernet.amazon.de) an und trage deine Website-URL (`https://vitalmetric552.github.io/`) dort ein. Wichtig:

- Amazon verlangt innerhalb der ersten 180 Tage mindestens 3 qualifizierte Verkäufe, sonst wird das Konto geschlossen.
- Jeder Affiliate-Link muss als solcher gekennzeichnet sein – das ist auf dieser Website bereits über den Hinweis im Footer und in den Artikeln umgesetzt.
- Die Buttons mit `data-amazon-search="..."` in den Artikeln erzeugen automatisch Amazon-Suchlinks mit deiner Tracking-ID. Wenn du stattdessen zu einem konkreten Produkt verlinken willst, nutze `data-amazon-asin="B0XXXXXXXX"` (die ASIN findest du in der Produkt-URL bei Amazon).

## Schritt 6: Pinterest

- Verifiziere deine Website in den [Pinterest-Business-Einstellungen](https://www.pinterest.com/business/hub/), damit dein Profil `vitalmetric552` mit der Domain verknüpft wird.
- Aktiviere **Rich Pins** für Artikel, damit Pinterest Titel & Beschreibung automatisch aus den Meta-Tags zieht (sind auf jeder Seite bereits hinterlegt).
- Pinne jeden neuen Artikel als eigenen Pin mit einem hochkant-Bild (empfohlenes Format 2:3, z. B. 1000×1500 px).

## Inhalte & Bilder ergänzen

- Aktuell nutzt die Seite dezente Farbverläufe statt Fotos (schnell, lizenzfrei, on-brand). Wenn du eigene Fotos/App-Screenshots hast, lege sie in `assets/img/` ab und ersetze z. B. die `.screenshot`- oder `.thumb`-Elemente im HTML durch `<img src="...">`.
- Weitere Artikel kannst du nach dem Muster der vorhandenen Dateien in `artikel/` ergänzen – Kopiere eine bestehende Datei, passe Titel, Text und Amazon-Suchbegriffe an, und verlinke sie von der Startseite aus.

## Lokal testen

Du kannst die Seite vor dem Hochladen lokal ansehen, indem du `index.html` im Browser öffnest (Doppelklick reicht, es ist kein Server nötig).
