# SCCH Kostenrechner: Wissenslücke

Webrechner für Betriebe: Was kosten Lehrlingsausbildung und Wissensübergabe bei Pensionierungen in den nächsten zwölf Monaten?

**➡ [Rechner öffnen](https://software-competence-center-hagenberg.github.io/wissensluecke/)**

## Was der Rechner ermittelt

| Ergebnis | Inhalt |
| --- | --- |
| Lehrlingsausbildung | Zeit der Ausbildenden, Lehrlingseinkommen inkl. Nebenkosten, weitere Ausbildungskosten |
| Übergabe und Einarbeitung | Übergabezeit der ausscheidenden Personen, bewertetes Produktivitätsdefizit der Nachfolge |
| Modellkosten | Summe der beiden Bereiche |
| Opportunitätskosten (optional) | Geschätzter Wert entgangener produktiver Arbeit |

Die Opportunitätskosten werden getrennt ausgewiesen und nicht zu den Modellkosten addiert, damit derselbe Zeitaufwand nicht doppelt zählt. Förderungen und produktive Leistungen der Lehrlinge werden nicht gegengerechnet.

Das eingebaute Beispiel ist fiktiv; seine Werte sind keine Branchenrichtwerte. Formeln, Quellen und Grenzen des Modells sind im Rechner selbst dokumentiert.

## Datenschutz

Die Berechnung läuft vollständig im Browser. Eingaben werden nicht übertragen. Sie werden nur im `sessionStorage` des Browser-Tabs zwischengespeichert, damit sie beim Neuladen der Seite erhalten bleiben. „Eingaben zurücksetzen“ löscht sie sofort, sonst werden sie in der Regel mit dem Schließen des Tabs entfernt.

Nur auf Knopfdruck („Eingaben in diesem Browser merken“) legt der Rechner zusätzlich eine Kopie im `localStorage` ab und lädt sie beim nächsten Öffnen. Spätere Änderungen werden erst mit „Gespeicherte Eingaben aktualisieren“ übernommen. „Gespeicherte Eingaben löschen“ und „Eingaben zurücksetzen“ entfernen die Kopie sofort. Nach 90 Tagen wird sie nicht mehr geladen und beim nächsten Öffnen des Rechners gelöscht.

Das Link-Symbol neben „Ergebnis für zwölf Monate“ kopiert einen Link, der die Eingaben enthält. Sie stehen hinter dem `#` und werden beim Öffnen nicht an den Server gesendet. Wer den Link erhält, kann die Eingaben aber lesen. Werte der Opportunitätskosten sind nur enthalten, wenn deren Schätzung eingeschaltet ist.

Alle GitHub-Pages-Projekte der Organisation teilen sich denselben Origin und könnten technisch auf die Kopie zugreifen.

## Entwicklung

Die gesamte Anwendung steckt in [`index.html`](index.html): HTML, CSS, JavaScript und die eingebettete Schrift. Es gibt keine Abhängigkeiten und keinen Build-Schritt. Zum Testen die Datei direkt im Browser öffnen.

Beim Ändern beachten:

- **Content Security Policy:** Externe Skripte, Stylesheets, Schriften und Bilder sowie Netzwerkanfragen sind blockiert. Skripte, Styles und Schriften müssen in der Datei eingebettet sein.
- **Beispielwerte:** Sie stehen im Attribut `data-demo` des jeweiligen Eingabefelds. Bei Änderungen auch den Quellenhinweis unter dem Feld, die Erläuterungen und das Datum im Abschnitt „Quellen und Grenzen der Berechnung“ prüfen.
- **Formeln:** Die Berechnung liegt in `calculate()` und `onboarding()`. Bei Änderungen auch den Abschnitt „So wird gerechnet“ anpassen.
- **Ergebnislinks:** Sie verwenden die `id` der Eingabefelder als Parameternamen. Werden Felder umbenannt, verlieren bestehende Links die betroffenen Werte. Links speichern keine Ergebnisse; sie werden beim Öffnen neu berechnet. Weicht die Version ab, weist der Rechner darauf hin.
- **Version:** Die Versionsnummer steht im Fußbereich der Seite (`class="version"`) und wird bei Veröffentlichungen von Hand erhöht.

## Deployment

GitHub Pages veröffentlicht das Wurzelverzeichnis des Branches `main`. Jeder Push auf `main` geht damit automatisch live, meist innerhalb weniger Minuten. Änderungen daher vorher lokal prüfen.

Die Einstellungen liegen im Repository unter *Settings → Pages*.

## Schrift

[Manrope](https://github.com/sharanda/manrope), eingebettet unter der [SIL Open Font License 1.1](https://openfontlicense.org). Copyright 2019 The Manrope Project Authors.

## Copyright

© 2026 Software Competence Center Hagenberg GmbH
