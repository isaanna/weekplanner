# Mein Lebenskompass – einrichten

Willkommen! Dieses Paket enthält eine eigene, leere Kopie der App „Mein Lebenskompass“ mit einem Kochbuch voller Rezepte. Du richtest sie in deinem eigenen Claude-Konto ein. Deine Daten gehören nur dir, niemand sonst sieht sie.

## Inhalt

- `lebenskompass.html` – das Programm (ohne persönliche Daten)
- `lebenskompass-rezepte.json` – die Rezepte zum Importieren
- `LIESMICH.md` – diese Anleitung

## Was du brauchst

- Ein Konto bei **claude.ai** (am besten am Computer einrichten, danach geht alles auch auf dem Handy)

## 1. App erstellen (ca. 5 Minuten)

1. Auf claude.ai einen neuen Chat öffnen.
2. Die Datei `lebenskompass.html` in den Chat ziehen.
3. Diesen Text dazuschreiben und abschicken:

   > Bitte veröffentliche diese Datei unverändert als Artifact mit capabilities {"db": {}, "sample": {"images": true}, "downloads": true, "user": {}}.

   Wichtig: genau diese Freigaben, sonst fehlen später Funktionen wie der Fotoassistent.

4. Claude veröffentlicht die App und zeigt dir den Link. Öffne ihn.
5. Prüfen: **Profil & Regeln** → ganz unten **Funktionen dieser App**. Dort sollte überall ✓ stehen. Steht irgendwo ✗, zeigt die App einen Satz, den du Claude im selben Chat schickst. Claude veröffentlicht die App dann mit allen Freigaben neu, deine Daten bleiben erhalten.

## 2. Rezepte importieren

In der App: **Profil & Regeln** → ganz unten **App weitergeben** → **Rezepte importieren** → `lebenskompass-rezepte.json` wählen.

## 3. Eigene Daten anlegen

Alles unter **Profil & Regeln**:

- **Profil** anlegen: Geburtsdatum, Größe, Gewicht, Zielgewicht, Tempo, Aktivität. Daraus berechnet die App deinen Tagesbedarf.
- **Regeln für Claude**: verbotene Lebensmittel und Allergien, Vorlieben (z. B. vegetarisch, viel Kartoffeln) und weitere Regeln. Claude beachtet sie beim Ordnen neuer Rezepte und beim Planen der Woche.
- Auf der Startseite einmal bei **„Wer bist du?“** deinen Namen antippen.
- Optional im Reiter **Zyklus** die letzten Tage eintragen und in den Einstellungen dein Profil zuordnen.

Hinweis: Die Rezepte wurden für eine Person mit eigenen Vorlieben zusammengestellt (viel Kartoffeln und Fleisch, einige Zutaten ausgelassen). Lösch oder ergänze im Kochbuch, was nicht zu dir passt.

## 4. Auf den Startbildschirm legen

- **iPhone:** Link in Safari öffnen → Teilen → „Zum Home-Bildschirm“.
- **Android:** Link in Chrome öffnen → ⋮ → „Zum Startbildschirm hinzufügen“.

## 5. Optional: Einkaufsliste an Bring!

Damit „In Bring! öffnen“ im Wochenplan funktioniert, brauchst du einen kleinen eigenen Helfer bei Cloudflare (kostenlos, ca. 10 Minuten). Frag Claude in deinem Chat:

> Hilf mir, für meine Lebenskompass-App einen Bring!-Helfer als Cloudflare Worker einzurichten. Er soll eine Einkaufsliste aus den Link-Parametern t (Titel) und i (Artikel, mehrfach) als schema.org-Recipe-Seite ausgeben.

Die Adresse des Helfers trägst du dann unter **Profil & Regeln → Bring!** ein.

## Gut zu wissen

- Nährwerte sind Schätzungen. Der Zyklus-Kalender ist keine Verhütungsmethode und keine medizinische Beratung.
- Wenn du die App mit jemandem teilen willst (z. B. Partner), lade die Person im Teilen-Menü des Artifacts per E-Mail ein.
