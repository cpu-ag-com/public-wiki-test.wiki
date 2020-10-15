### Git verwaltet grundsätzlich immer ein Verzeichnis auf der lokalen Festplatte.

Dieses wird von Git überwacht und protokolliert jegliche Änderung. Die Protokollierung erfolgt im Unterverzeichnis **.git**.

Git kann dann auch mit einem Server verbunden werden. Wenn man das gemacht hat, kann man mit dem Befehl **push** die lokalen Änderungen zum Server hochladen und mit **pull** den aktuellen Stand vom Server holen, der dann in das lokale Verzeichnis integriert wird.

Wenn man **clone** auf ein Server Repository macht, wird eine Kopie des Repositories zusammen mit dem entsprechenden .git-Verzeichnis in einem lokalen Verzeichnis gespeichert. Dort beginnt dann Git wieder wie oben beschrieben.

Im Grund ist die lokale Verwaltung und Änderungsverfolgung alles, was Git hauptsächlich leistet. Auch auf einen Server. Durch die Verbindung mit anderen Gits können die Änderungen untereinander durch **pull** und **push** abgeglichen werden.

Das ist eigentlich alles, was man wissen muss.

_Und wenn das alles falsch ist, dann seht das einfach nur als einen Test des Editors vom Wiki an ^^_

[[Home]]

## Ein kompletter Ablauf mit CLI

*Ich hoffe, Andi ist mir nicht böse, wenn ich mich hier einfach mal einklinke, um einen kompletten Ablauf auf Commandozeilen-Ebene zu skizzieren*

Hier gehe ich davon aus, dass Ihr mit einer bereits auf GitHub bestehenden Repository arbeitet und nicht eine neue lokal und dann remote anlegen wollt. Wenn Letzteres Euer Ziel ist, könnt Ihr mich fragen, das mache ich auf meinem Server dauern :-)

Da ich immer mit *git-bash* arbeite (einer bash-Emulation mit installiertem Git für Windows; gibt es in installierbarer oder portierbarer Version), gebe ich hier die Kommandos entsprechend formatiert an. Wer mit *cmd* oder mit *Power Shell* arbeitet, kann das hier gerne ergänzen.

*$>* steht für den bash-Prompt.

```bash
# Repository BlibBlub klonen; <user> steht für Euren Benutzer-Namen, <pw> steht für Euer Password
# Die Dateien werden in das Verzeichnis kopiert, wo Ihr Euch gerade befindet; 
$> git clone https://<user>:<pw>@github.com/cpu-ag-com/BlibBlub.git

# ... in der Zwischenzeit habt Ihr nun lokal etwas geändert und wollt es *lokal* versionieren
# ... Status der Dateien abfragen
$> git status

# ... alle Dateien, deren Änderungen Ihr übernehmen wollt aufnehmen
$> git add blub.txt blib.md

# ... alle Änderungen an blab.js, die Ihr nicht haben wollt, verwerfen
$> git checkout -- blab.js

# ... alle übernommene Änderungen committen
$> git commit -m "ein sinnvoller kommentar zu den änderungen"

# ... Euren aktuellen Stand mit dem remote aktuellen Stand abgleichen / mergen
$> git pull

# hier kommt die Stunde der Wahrheit: u.U. müsst Ihr die Konflikte auflösen
# die beim Mergen entstanden sind.
# Das passiert aber im Editor.

# ... den aktuellen, konfliktlosen Stand zurück in die remote Repository übernehmen
$> git push

# Voilà! Ihr seid fertig.

```