# Lokalisierung von Texten in Angular
### Konfiguration

Für die Übersetzung von Texten in Angular werden zwei Bibliotheken benötigt. Diese werden so installiert:

`ng add @angular/localize`

`npm install @locl/core`

@angular/localize ermöglicht generell die Lokalisierbarkeit in Angular. Die Bibliothek stellt Funktionen zur Verfügung, die Code- und HTML-Dateien nach markierten Texten durchsucht, diese extrahiert und als übersetzbare Dateien zur Verfügung stellt.

@locl/core stellt Funktionen zur Verfügung, um die Lokalisierung zur Laufzeit zu laden. Die genaue Vorgehensweise dafür wird erst noch ermittelt. Zur Zeit werden die Lokalisierungen beim Start der Anwendung geladen. Später wird das vermutlich für die einzelnen Module dynamisch gemacht.