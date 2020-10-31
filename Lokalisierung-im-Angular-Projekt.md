# Lokalisierung von Texten in Angular

## tl;dr
- im Code Strings mit _```$localize `...` ``` markieren
- im HTML Tags, deren Inhalt übersetzt werden soll, mit dem Attribut ```i18n``` versehen
- Attribute in HTML Tags, die übersetzt werden sollen, müssen mit zusätzlichem Attribut ```i18n-attribute``` markiert werden

Näheres dazu gibt unter weiter unten bei ["Vorgehen bei der Programmierung"](#vorgehen-bei-der-programmierung) zu lesen 

_(Lösung für lokale Links: Mouse-hover über der Überschrift (im Read-Mode), daraufhin erscheint links neben der Überschrift ein Ketten-Zeichen. Darauf mit der Maus und "Adresse des Links kopieren". An der benötigten Stelle einen Link setzen mit in eckigen Klammern den Label des Links gefolgt von dem Hash-Teil des Links in den runden Klammern; s. den Link oben)_

### Konfiguration

Für die Übersetzung von Texten in Angular werden zwei Bibliotheken benötigt. Sie sind schon in der _package.json_ vorhanden, so dass sie über _npm install_ geladen werden können. Ohne das werden sie so installiert:

```
ng add @angular/localize
npm install @locl/core
```

@angular/localize ermöglicht generell die Lokalisierbarkeit in Angular. Die Bibliothek stellt Funktionen zur Verfügung, die Code- und HTML-Dateien nach markierten Texten durchsuchen, diese extrahieren und als übersetzbare Dateien zur Verfügung stellen.

@locl/core stellt Funktionen zur Verfügung, um die Lokalisierung zur Laufzeit zu laden. Die genaue Vorgehensweise dafür bei lazy loading wird erst noch ermittelt. Zur Zeit werden die Lokalisierungen beim Start der Anwendung geladen. Später wird das vermutlich für die einzelnen Module dynamisch gemacht.

### Erstellung der Lokalisierung

Die Lokalisierung wird über die _package.json_ ausgeführt. Im dortigen script "localize" werden folgende Schritte durchgeführt:

1. Extraktion der markierten Texte aus den HTML-Templates und den Code-Dateien
1. Erstellung der Datei src/locale/messages.de-DE.xlf
1. Übersetzung dieser Datei in eine xlf-Datei pro Sprache
1. Erstellung der Datei src/locale/messages.ts aus den übersetzten xlf-Dateien

Die Datei src/locale/messages.de-DE.xlf kann dann von Übersetzern bearbeitet werden. Hier ist die Webseite [Crowdin.com](https://crowdin.com) empfehlenswert. Dort meldet man sich an, lädt die Datei im Projekt hoch und kann dann mit einer Webanwendung die Übersetzung selbst vornehmen oder ebenfalls angemeldeten Benutzern die Möglichkeit geben, die Übersetzung durchzuführen. Dort sind auch professionelle Übersetzer zu Gange, die damit ihr Geld verdienen. Ein Account dort ist für OpenSource Projekte kostenlos, für Firmen kostet er nach einer Testphase etwas.

### Vorgehen bei der Programmierung

#### Texte im Code

Texte im Code, die übersetzt werden sollen, sind mit Apostrophen zu umgeben und davor ist _$localize_ anzugeben.

Beispiel: "Kunde" soll übersetzt werden. Bisheriger Code:

```let title = 'Kunde';```

Lokalisierbarer Text:

```let title = $localize `Kunde`;```

Die Apostrophe sind dabei wichtig, da _$localize_ eine tag-Function ist, die das, was dahinter kommt als Parameter übernimmt.

#### Texte in HTML

Texte in HTML müssen auch speziell markiert werden. Dies geschieht bei Inhalten von Tags über das Hinzufügen des Attributs _i18n_ zu dem entsprechenden Tag. 

```<div i18n>Kunde</div>```

Das Beispiel legt fest, dass Kunde übersetzt werden soll.

Dabei ist zu beachten, dass innerhalb des Tags keine Unter-Tags vorhanden sein dürfen. Wenn dort Text und Tags vorhanden sind, muss der Text in ein Tag ```<ng-container i18n>...</ng-container>``` eingeschlossen werden.

Wenn in einem Tag Attribute vorkommen, die übersetzt werden müssen, werden diese ebenfalls mit einem Attribut für dieses Attribut versehen.

```<input label="Name des Kunden" i18n-label>```

Im Beispiel wird das Attribut ```label``` durch ```i18n-label``` als Attribut festgelegt, das übersetzt werden muss.

#### Id Definition

Bei den meisten Texten ist die Definition einer Id nicht erforderlich. Die Extraktoren erstellen eine Id aus dem zu übersetzenden Text, was dann dazu führt, dass gleiche Texte an verschiedenen Programmstellen immer gleich übersetzt werden. Eine Id ist aber dann erforderlich, wenn zwei Texte, die gleich aussehen eine unterschiedliche Bedeutung haben. Zum Beispiel ist im Deutschen umfahren (bypass) genau das Gegenteil von umfahren (run over). 

Die Definition der Id im Sourcecode erfolgt zwischen zwei Doppelpunkten vor dem eigentlichen Text. Nach dem ersten Doppelpunkt kommen zwei Atkins, danach die Id und danach wieder ein Doppelpunkt. Für die Id "customer" sieht das dann so aus:

```let title = $localize `:@@customer:Kunde`;```

In HTML wird die Id einfach als Inhalt des Attributs angegeben. Auch hier werden zwei Atkins vorne angegeben. Die Doppelpunkte entfallen

```<div title="Unser Kunde" i18n="@@customer" i18n-title="@@customertitle">Kunde</div>```

### Anwendung der Lokalisierungs-Tools

#### Vorgehen bei der Lokalisierung

Die Lokalisierung innerhalb der Anwendung wird zur Laufzeit durch Auswertung der oben beschriebenen Markierungen im Code und in den Templates durch das Framework ausgeführt. Hierzu wird eine Datei namens ```messages.ts``` verwendet, in der sich die Originaltexte mit ihrer Id und deren jeweilige Übersetzung befinden. Beim Start der Anwendung wird die benötigte Sprache aus dieser Datei geladen und während der Laufzeit vom Framework in die entsprechenden Elemente übertragen.

Zur Erstellung dieser Datei werden die zu übersetzenden Texte sowie deren Übersetzungen benötigt. Dazu müssen die Texte aus dem Sourcecode extrahiert werden, was über das Tool ```xi18n``` von Angular erfolgt. Dieses erstellt eine XLF Datei, welche die Texte in XLIFF (XML Localization Interchange File Format) enthält. Diese Datei kann nun einem Übersetzer gegeben werden, damit er die Übersetzungen vornimmt (näheres unter ["Übersetzung der Texte"](#%C3%9Cbersetzung-der-texte)).

Man erhält dann für jede Sprache eine XLF-Datei, welche die Übersetzungen beinhaltet. Diese Dateien werden dann durch ein von uns entwickeltes Tool names dev-localizer in die Datei ```messages.ts``` übersetzt.

#### Schrittweise Vorgehensweise
 
1. Markierung der Texte im Code und in HTML
1. Aufruf von ```i18n-extract``` in package.json. Das erzeugt die Datei **./src/locale/messages.de-DE.xlf** mit allen zu übersetzenden Texten
1. Übersetzung der Datei **messages.de-DE.xlf**
1. Aufruf von ```i18n-createJson``` in package.json
1. Dadurch wurde die Datei **./src/locale/messages.json** erstellt und der Quellcode der Anwendung ist vollständig

#### Übersetzung der Texte

Man kann die erzeugte XLF-Datei durchaus jemandem geben und ihm sagen 

"_Hier hast Du eine Datei im XML-Format. Schreib zu allem, was Du in einem source-Tag siehst eine Übersetzung in ein target-Tag und benenne die neue Datei dann nach dem Schema messages.{locale}.xlf._" 

Anschliessend wird dann das Ergebnis wie oben beschrieben verwenden.

Aber es gibt bessere Möglichkeiten. Eine dieser Möglichkeiten war das [Google Translator Toolkit](https://en.wikipedia.org/wiki/Google\_Translator\_Toolkit), was aber Ende 2019 eingestellt wurde. Eine andere Möglichkeit ist [Crowdin.com](https://crowdin.com). Das ist eine Webseite, auf der man Projekte anlegen und verwalten kann, die der Übersetzung bedürfen. Man benötigt dort einen Account, der zunächst kostenlos ist und das für OpenSource Projekte auch bleibt. Für professionelle Projekte wird eine monatliche Gebühr fällig.

Auf der Webseite legt man sich zunächst ein Projekt an und legt dort die Quellsprache und die Zielsprachen fest. Dann lädt man die Dateien hoch, die übersetzt werden müssen. Bei uns wäre das die ```messages.de-DE-xlf```. Diese Dateien stehen dann in den entsprechenden Zielsprachen zur Übersetzung zur Verfügung. 

Der Übersetzer meldet sich dann in dem Projekt auf Crowdin an und ruft die Datei unter der Sprache auf, in die er übersetzen möchte. Es wird ihm dann eine Liste der zu übersetzenden Texte angezeigt, deren Übersetzung er dann dort direkt eingeben kann. Die Änderungen werden jeweils sofort gespeichert und stehen dann auch unmittelbar zum Download zur Verfügung. 

Der Download wird vom Projektmanager ausgeführt. Das kann auch über die API von Crowdin automatisiert im Buildprozess integriert werden. Die Übersetzungen werden für den Download in eine Zip-Datei gepackt. Diese beinhaltet eine Verzeichnisstruktur, in der für jede Sprache die entsprechenden Dateien vorhanden sind.

Diese Dateien werden dann wie oben beschrieben unter **./src/locale** gespeichert und dann in den Sourcecode integriert.