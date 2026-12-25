<p align="center"><img src="logo.webp" alt="Wortwirbel" width="280"></p>

# Wortwirbel

Das Wortspiel «Stadt, Land, Fluss» für den Browser, mit eigenen Kategorien. Ohne Konto und ohne Installation.

**[Jetzt spielen](https://purpleprogrammer.github.io/Wortwirbel/)**

![Eine laufende Runde mit dem Buchstaben B](vorschau.png)

## So wird gespielt

1. **Buchstabe ziehen:** Danach läuft die Zeit, anfangs 2 Minuten.
2. **Ausfüllen:** Finde zu jeder Kategorie ein Wort mit diesem Buchstaben. Mit Enter oder Tab springst du zum nächsten Feld. Ä, Ö und Ü zählen als A, O und U.
3. **Stopp:** Wer zuerst fertig ist, ruft «Stopp», und alle drücken die Schaltfläche.
4. **Werten:** Vergleicht eure Antworten und vergebt die Punkte.

| Punkte | Wofür |
| --- | --- |
| 20 | Nur du hast in dieser Kategorie etwas |
| 10 | Dein Wort kommt nur einmal vor |
| 5 | Jemand hat dasselbe Wort |
| 0 | Falsch oder leer |

Das Spiel schlägt 10 Punkte vor, wenn der Anfangsbuchstabe stimmt. Ob das Wort zur Kategorie passt, entscheidet ihr.

## Zusammen spielen

Unter «Zusammen spielen» erhältst du einen Link. Wer ihn öffnet, spielt auf dem eigenen Gerät mit denselben Kategorien und derselben Buchstabenfolge.

Oben steht dann eine Kennung mit der Anzahl gezogener Buchstaben. Ist beides bei allen gleich, bekommt ihr denselben nächsten Buchstaben. Wer später dazukommt, steigt mit einem neu kopierten Link beim aktuellen Stand ein.

Die Geräte sind nicht live verbunden. Zieht den Buchstaben gleichzeitig und vergleicht danach mündlich oder per Chat. Überspringt ihr einen Buchstaben, müssen es alle tun.

## Anpassen

Unter «Spiel anpassen» änderst du:

- **Kategorien:** umbenennen, verschieben, hinzufügen oder entfernen
- **Zeit pro Runde:** 1 bis 5 Minuten oder ohne Limit
- **Darstellung:** hell, dunkel oder wie das Gerät
- **Buchstaben:** Q, X und Y sind anfangs ausgeschaltet

Einstellungen und Punkte bleiben im Browser auf deinem Gerät gespeichert.

### Eigene Standardkategorien

Für eine eigene Version passt du in `index.html` diese Zeile an:

```js
const STANDARD=['Stadt','Land','Weihnachten','Tiere','Familie','Beruf','Vornamen','Essen','Farbe'];
```

## Lokal starten

Repository herunterladen und `index.html` im Browser öffnen. Einen Build-Schritt gibt es nicht.

## Gestaltung und Lizenzen

- Der Code von Wortwirbel steht unter der [MIT-Lizenz](LICENSE). Copyright (c) 2026 PurpleProgrammer.
- Ausgenommen ist das Wortwirbel-Logo (`logo.webp`, `icon.png` und die Abbildung in `vorschau.png`). Alle Rechte daran bleiben vorbehalten. Verwende für eigene Versionen ein eigenes Logo.
- Gestaltet mit [Chroma](https://github.com/PurpleProgrammer/Chroma), Theme Jade. MIT-Lizenz, siehe [LICENSE-Chroma.txt](LICENSE-Chroma.txt).
- Schrift Inter unter der SIL Open Font License 1.1, siehe [Inter-OFL.txt](fonts/Inter-OFL.txt).
