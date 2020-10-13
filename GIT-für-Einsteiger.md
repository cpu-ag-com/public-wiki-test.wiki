### Git verwaltet grundsätzlich immer ein Verzeichnis auf der lokalen Festplatte.

Dieses wird von Git überwacht und protokolliert jegliche Änderung. Die Protokollierung erfolgt im Unterverzeichnis **.git**.

Git kann dann auch mit einem Server verbunden werden. Wenn man das gemacht hat, kann man mit dem Befehl **push** die lokalen Änderungen zum Server hochladen und mit **pull** den aktuellen Stand vom Server holen, der dann in das lokale Verzeichnis integriert wird.

Wenn man **clone** auf ein Server Repository macht, wird eine Kopie des Repositories zusammen mit dem entsprechenden .git-Verzeichnis in einem lokalen Verzeichnis gespeichert. Dort beginnt dann Git wieder wie oben beschrieben.

Im Grund ist die lokale Verwaltung und Änderungsverfolgung alles, was Git hauptsächlich leistet. Auch auf einen Server. Durch die Verbindung mit anderen Gits können die Änderungen untereinander durch **pull** und **push** abgeglichen werden.

Das ist eigentlich alles, was man wissen muss.

_Und wenn das alles falsch ist, dann seht das einfach nur als einen Test des Editors vom Wiki an ^^_

[[Home]]