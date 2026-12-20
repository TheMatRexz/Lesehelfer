# 🔊 Lesehelfer

**Der Lesehelfer liest Texte laut vor – aus Spielen, vom Desktop und in VR.**
Englische Texte kann er gleich ins Deutsche übersetzen.
Gemacht für Menschen, denen Lesen schwerfällt.

## Was kann er?

- 🎮 **Spiele:** Textfeld einmal markieren – jeder neue Text wird von selbst vorgelesen.
- 🖱️ **Desktop:** Mit der Maus auf einen Text zeigen – in Programmen, auf Webseiten, in Menüs.
- 🥽 **VR:** Controller-Taste halten, auf den Text zielen, loslassen. Mit SteamVR (getestet mit Oculus Rift S und Pico 4).
- 🌍 **Übersetzen:** Englisch → Deutsch, direkt auf deinem PC.

## Herunterladen und starten

1. **[Lesehelfer.zip herunterladen](../../releases/latest/download/Lesehelfer.zip)** (ca. 300 MB) – oder unter **[Releases](../../releases)**.
2. Rechtsklick auf die ZIP-Datei → **„Alle extrahieren…“** → **„Extrahieren“**.
3. Im neuen Ordner **Lesehelfer_starten.bat** doppelklicken.

Fertig! Man muss nichts installieren – alles ist schon dabei.
Kommt eine blaue Windows-Warnung: **„Weitere Informationen“** → **„Trotzdem ausführen“**.

Eine Anleitung mit Bildern liegt im Ordner: **ANLEITUNG.pdf**

## Was brauche ich?

- Windows 10 oder 11 (64 Bit)
- ca. 1 GB freier Platz
- Internet nur für die schöne Stimme und für Updates (geht auch ohne)
- Für VR: SteamVR

## Datenschutz

- Bilder vom Bildschirm, erkannter Text und die Übersetzung **bleiben auf deinem PC**.
- **Schöne Stimme:** Der vorgelesene Text geht an Microsoft, damit daraus Sprache wird. Wer das nicht will, wählt beim ersten Start die **einfache Stimme** (nur auf dem PC).
- **Updates:** Beim Start wird bei GitHub nachgefragt, ob es eine neue Version gibt. Abschaltbar. Updates werden **nie ohne Frage** installiert und sind digital unterschrieben.
- Vorgelesene Texte werden **nicht gespeichert**. Der Entwickler bekommt **keine** Daten.

## Hilfe und Fehler melden

Etwas klappt nicht? Unter **[Issues](../../issues)** melden. Hilfreich ist die neueste Datei aus dem Ordner `protokoll`.

## Lizenz

Der Lesehelfer steht unter der **MIT-Lizenz** (siehe [`LICENSE`](LICENSE)).
Er benutzt Bausteine von anderen, zum Beispiel RapidOCR, Argos Translate, CTranslate2 und edge-tts.
Deren Lizenzen stehen in [`DRITTANBIETER.txt`](DRITTANBIETER.txt) und im Ordner [`lizenzen`](lizenzen).

*Hinweis: Die schöne Stimme nutzt den Vorlese-Dienst von Microsoft Edge. Das ist kein offizieller Dienst für andere Programme und kann sich ändern. Dann nimmt der Lesehelfer automatisch die Windows-Stimme.*
