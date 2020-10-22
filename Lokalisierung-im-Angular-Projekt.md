# Lokalisierung von Texten in Angular

## tl;dr
- im Code Strings mit _$localize \`...\`_ markieren
- im HTML Tags, deren Inhalt übersetzt werden soll, mit dem Attribut _i18n_ versehen
- Attribute in HTML Tags, die übersetzt werden sollen, müssen mit zusätzlichem Attribut _i18n-attribute_ markiert werden

Näheres dazu gibt unter weiter unten bei "Vorgehen bei der Programmierung" zu lesen 

_(Anm. des Editors: ich habe absolut keine Ahnung, wie Links auf die eigene Seite funktionieren. Alles, was ich im Internet gefunden habe, funktioniert hier nicht. Wenn das jemand weiss, bitte hier einen Link zu dem Abschnitt "Vorgehen bei der Programmierung" einfügen.)_

### Konfiguration

Für die Übersetzung von Texten in Angular werden zwei Bibliotheken benötigt. Sie sind schon in der _package.json_ vorhanden, so dass sie über _npm install_ geladen werden können. Ohne das werden sie so installiert:

`ng add @angular/localize`

`npm install @locl/core`

@angular/localize ermöglicht generell die Lokalisierbarkeit in Angular. Die Bibliothek stellt Funktionen zur Verfügung, die Code- und HTML-Dateien nach markierten Texten durchsucht, diese extrahiert und als übersetzbare Dateien zur Verfügung stellt.

@locl/core stellt Funktionen zur Verfügung, um die Lokalisierung zur Laufzeit zu laden. Die genaue Vorgehensweise dafür wird erst noch ermittelt. Zur Zeit werden die Lokalisierungen beim Start der Anwendung geladen. Später wird das vermutlich für die einzelnen Module dynamisch gemacht.

### Erstellung der Lokalisierung

Die Lokalisierung wird über die package.json ausgeführt. Im dortigen script "localize" werden folgende Schritte durchgeführt:

- Extraktion der markierten Texte aus den HTML-Templates
- Kompilierung der Anwendung
- Extraktion der markierten Texte aus den JS-Dateien des Kompilats
- Zusammenführung der beiden Extraktionsdateien in die Datei src/locale/messages.de.xlf

Die Datei src/locale/messages.de.xlf kann dann von Übersetzern bearbeitet werden. Hier ist die Webseite [https://crowdin.com](https://crowdin.com) empfehlenswert. Dort meldet man sich an, lädt die Datei im Projekt hoch und kann dann mit einer Webanwendung die Übersetzung selbst vornehmen oder ebenfalls angemeldeten Benutzern die Möglichkeit geben, die Übersetzung durchzuführen. Dort sind auch professionelle Übersetzer zu Gange, die damit ihr Geld verdienen. Ein Account dort ist für OpenSource Projekte kostenlos, für Firmen kostet er nach einer Testphase etwas.

### Vorgehen bei der Programmierung

#### Texte im Code

Texte im Code, die übersetzt werden sollen sind mit Apostrophen zu umgeben und davor ist _$localize_ anzugeben.

Beispiel: "Kunde" soll übersetzt werden. Bisheriger Code:

`let title = 'Kunde';`

Lokalisierbarer Text:

let title = $localize \`Kunde\`;

_(Anm. des Editors: Der Code kann nicht als Code formatiert werden, weil ich es nicht geschafft habe, des Apostroph innerhalb eines Codeabschnitts darzustellen. Die Formatierungmöglichkeiten dieses Wikis scheinen sehr rudimentär zu sein.)_

Die Apostrophe sind dabei wichtig, da _$localize_ eine tag-Function ist, die das, was dahinter kommt als Parameter übernimmt.

#### Texte in HTML

Texte in HTML müssen auch speziell markiert werden. Dies geschieht bei Inhalten von Tags über das Hinzufügen des Attributs _i18n_ zu dem entsprechenden Tag. 

`<div i18n>Kunde</div>`

Das Beispiel legt fest, dass Kunde übersetzt werden soll. Auch hier ist es unbedingt erforderlich, dass eine Id vergeben wird, die in der Datei eindeutig ist. Das erfolgt wieder über Angabe von zwei Atkins gefolgt von der Id.

Dabei ist zu beachten, dass innerhalb des Tags keine Unter-Tags vorhanden sein dürfen. Wenn dort Text und Tags vorhanden sind, muss der Text in ein Tag _\<ng-container i18n\>...\</ng-container\>_ eingeschlossen werden.

Wenn in einem Tag Attribute vorkommen, die übersetzt werden müssen, werden diese ebenfalls mit einem Attribut.

`<input label="Name des Kunden" i18n-label>`

Im Beispiel wird das Attribut _label_ durch _i18n-label_ als Attribut festgelegt, das übersetzt werden muss.

##### Id Definition

Bei den meisten Texten ist die Definition einer Id nicht erforderlich. Die Extraktoren erstellen eine Id aus dem zu übersetzenden Text, was dann dazu führt, dass gleiche Texte an verschiedenen Programmstellen immer gleich übersetzt werden. Eine Id ist aber dann erforderlich, wenn zwei Texte, die gleich aussehen eine unterschiedliche Bedeutung haben. Zum Beispiel ist im Deutschen umfahren (bypass) genau das Gegenteil von umfahren (run over). 

Die Definition der Id im Sourcecode erfolgt zwischen zwei Doppelpunkten vor dem eigentlichen Text. Nach dem ersten Doppelpunkt kommen zwei Atkins, danach die Id. Für die Id "customer" sieht das dann so aus:

let title = $localize \`:@@customer:Kunde\`;

In HTML wird die Id einfach als Inhalt des Attributs angegeben. Auch hier werden zwei Atkins vorne angegeben.

`<div title="Unser Kunde" i18n="@@customer" i18n-title="@@customertitle">Kunde</div>`

