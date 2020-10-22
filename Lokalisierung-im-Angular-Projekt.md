# Lokalisierung von Texten in Angular

## tl;dr
- im Code Strings mit _$localize_ markieren
- im HTML Tags, deren Inhalt übersetzt werden soll, mit dem Attribut _i18n_ versehen
- Attribute in HTML Tags, die übersetzt werden sollen, müssen mit zusätzlichem Attribut _i18n-attribute_ markiert werden

Näheres dazu gibt unter weiter unten bei "Vorgehen bei der Programmierung" zu lesen 

_(Anm. des Editors: ich habe absolut keine Ahnung, wie Links auf die eigene Seite funktionieren. Alles, was ich im Internet gefunden habe, funktioniert hier nicht. Wenn das jemand weiss, bitte hier einfügen.)_

### Konfiguration

Für die Übersetzung von Texten in Angular werden zwei Bibliotheken benötigt. Diese werden so installiert:

`ng add @angular/localize`

`npm install @locl/core`

@angular/localize ermöglicht generell die Lokalisierbarkeit in Angular. Die Bibliothek stellt Funktionen zur Verfügung, die Code- und HTML-Dateien nach markierten Texten durchsucht, diese extrahiert und als übersetzbare Dateien zur Verfügung stellt.

@locl/core stellt Funktionen zur Verfügung, um die Lokalisierung zur Laufzeit zu laden. Die genaue Vorgehensweise dafür wird erst noch ermittelt. Zur Zeit werden die Lokalisierungen beim Start der Anwendung geladen. Später wird das vermutlich für die einzelnen Module dynamisch gemacht.

### Erstellung der Lokalisierung

Die Lokalisierung wird über die package.json 

ng xi18n --outFile=src\\locale\\ex.html.xlf --i18nLocale=de-DE
tsc -p tsconfig.app.json
node_modules\\.bin\\localize-extract -l de-DE -s 'out-tsc/**/*.js' -f xlf -o src\\locale\\ex.code.xlf
xlf-merge src/locale/ex.html.xlf src/locale/ex.code.xlf -o src/locale/messages.de.xlf && rem del src\\locale\\ex.*.xlf

### Vorgehen bei der Programmierung

#### Texte im Code

Texte im Code, die übersetzt werden sollen sind mit Apostrophen zu umgeben und davor ist _$localize_ anzugeben.

Beispiel: "Kunde" soll übersetzt werden. Bisheriger Code:

`let title = 'Kunde';`

Lokalisierbarer Text:

let title = $localize \`:@@customer:Kunde\`;

_(Anm. des Editors: Der Code kann nicht als Code formatiert werden, weil ich es nicht geschafft habe, des Apostroph innerhalb eines Codeabschnitts darzustellen. Die Formatierungmöglichkeiten dieses Wikis scheinen sehr rudimentär zu sein.)_

Die Apostrophe sind dabei wichtig, da _$localize_ eine tag-Function ist, die das, was dahinter kommt als Parameter übernimmt.

Vor den eigentlichen Text muss eine Id geschrieben werden (im Beispiel ist die Id _customer_), die innerhalb der Datei eindeutig sein muss. Am Ende muss sie anwendungsweit eindeutig sein, was aber dann durch ein Tool sichergestellt wird.

##### Id Definition

Die Definition der Id erfolgt zwischen zwei Doppelpunkten. Nach dem ersten Doppelpunkt kommen zwei Atkins, danach die Id. Für die Id "Test" sieht das dann so aus:

`:@@Test:`

#### Texte in HTML

Texte in HTML müssen auch speziell markiert werden. Dies geschieht bei Inhalten von Tags über das Hinzufügen des Attributs _i18n_ zu dem entsprechenden Tag. 

`<div i18n="@@customer">Kunde</div>`

Das Beispiel legt fest, dass Kunde übersetzt werden soll. Auch hier ist es unbedingt erforderlich, dass eine Id vergeben wird, die in der Datei eindeutig ist. Das erfolgt wieder über Angabe von zwei Atkins gefolgt von der Id.

Dabei ist zu beachten, dass innerhalb des Tags keine Unter-Tags vorhanden sein dürfen. Wenn dort Text und Tags vorhanden sind, muss der Text in ein Tag _\<ng-container i18n="@@..."\>...\</ng-container\>_ eingeschlossen werden.

Wenn in einem Tag Attribute vorkommen, die übersetzt werden müssen, werden diese ebenfalls mit einem Attribut und einer zugehörigen Id versehen.

`<input label="Name des Kunden" i18n-label="@@customername">`

Im Beispiel wird das Attribut _label_ durch _i18n-label_ als Attribut festgelegt, das übersetzt werden muss und mit der Id _customername_ versehen.