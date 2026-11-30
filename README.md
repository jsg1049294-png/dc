# DC – Discord Browser

Moderne Dark-UI-Web-App, die Discord so direkt wie möglich in einer eigenen Oberfläche anbietet.

## Wichtig (technisch)

Discord setzt **X-Frame-Options: DENY**. Ein echtes Einbetten der Discord-Web-App in ein `<iframe>` ist **nicht möglich** und wird von Discord bewusst verhindert (Sicherheit gegen Token-Diebstahl, Clickjacking usw.).

Die App:

1. Versucht zuerst, `https://discord.com/app` in einem iframe zu laden.
2. Erkennt den Block (kein leerer weißer Bereich, keine falsche Erfolgsmeldung).
3. Zeigt eine klare Fallback-Oberfläche mit einem großen **„Discord öffnen“**-Button.
4. Öffnet Discord in einem neuen Tab oder Fenster – ohne Proxy, ohne Umgehung von Sicherheitsregeln.

## Features

- Dunkles Discord-inspiriertes Design (Blurple, abgerundete Ecken, moderne Buttons)
- Verschiebbare Menüleiste (visuelles Feedback)
- Buttons: Zurück · Neu laden · Discord-Startseite · Minimieren · Vollbild · Schließen
- Ladeanimation + saubere Fehlermeldung
- Responsive & touch-freundlich (iPad / Safari)
- Keine Downloads, keine kostenpflichtigen APIs, reine HTML/CSS/JS

## Schnellstart

### 1. GitHub Pages aktivieren (einmalig)

1. Öffne das Repository: https://github.com/jsg1049294-png/dc
2. Gehe zu **Settings → Pages**
3. Unter **Source** wähle **Deploy from a branch**
4. Branch: `main` · Folder: `/ (root)`
5. Speichern

Nach 1–2 Minuten ist die Seite erreichbar unter:

**https://jsg1049294-png.github.io/dc/**

### 2. Nutzen

- Die Seite öffnen.
- Kurz die Ladeprüfung abwarten.
- Auf **„Discord öffnen“** tippen → Discord startet in neuem Tab/Fenster.
- Dort normal anmelden und nutzen.

## Dateien

| Datei        | Beschreibung                          |
|--------------|---------------------------------------|
| `index.html` | Komplette App (HTML + CSS + JS)       |
| `README.md`  | Diese Anleitung                       |

## Einschränkungen (ehrlich)

- Kein echtes iframe-Embedding möglich (Discord-Sicherheit).
- Kein Proxy / kein Umgehen von X-Frame-Options / CSP.
- Fenster können vom Browser nicht in die Seite „eingezogen“ werden.
- Anmeldung und alle Discord-Funktionen funktionieren nur im geöffneten Discord-Tab/-Fenster.

## Lizenz

Frei verwendbar. Keine Garantie.
