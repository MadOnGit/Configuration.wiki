# Forget Your Windows Password

1. CD einlegen und von dieser starten
2. Reparaturoptionen auswählen
3. Problembehandlung -> Erweiterte Optionen
4. Laufwerksbuchsstaben vom installierten Windows herausfinden
4a. Befehl "c: dir" und mit anderen Buchstaben fortführen (d: dir, etc) bis Installtion gefunden wurde
5. Befehl "cd windows\system32" eingeben
6. Befehl "ren utilman.exe utilman.ex_" ausführen
7. Den Befhel "copy cmd.exe utilman.exe" eingeben
8. System herunterfahren, DVD entfernen und normal starten
9. Windowstaste + U drücken
10. Befehl "net user [kontoname] [neues Passwort]" eingeben. Achtung: Statt der Klammern Kontoname und das neue gewünschte Passwort eingeben
11. Enter drücken
