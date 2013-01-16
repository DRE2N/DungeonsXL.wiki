Im Editiermodus kann man verschiedene Schilder hinsetzen welche verschiedene Funktionen bewirken.

Jeder Dungeon braucht mindestens diese Schilder:

* lobby
* ready
* start
* end

***

![Lobby Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/lobby.jpg)

Dies erstellt den Lobby Spawnpunkt

***

![Ready Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/ready.jpg)

Dies erstellt ein "Bereit" Schild!

***

![Leave Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/leave.jpg)

Mit diesem Schild kann man den Dungeon und die Gruppe verlassen.

***

![Start Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/start.jpg)

Dieses Schild definiert den Punkt an welchem der Dungeon startet. Nach dem alle Spieler bereit sind werden sie dort hin teleportiert.

***

![End Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/end.jpg)

Dies ist das Ziel des Dungeons. Wen jeder der Gruppe das Schild berührt hat, ist der Dungeon erfolgreich abgeschlossen.

***

![Classes Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/classes.jpg)

Dies erstellt die Klassenauswahl Schilder. Man braucht nur ein Schild. Die Klassen werden dann beliebig weit nach rechts expandiert. Falls es nicht genügend Platz für alle Klassen hat, so kann man ein 2. Schild erstellen.

***

![Mob Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/mob.jpg)

Dies erstellt einen Mob-Spawnpoint. 

Auf der dritten Zeile definiert man den Typ. Hier kann man auch eigene Mobs verwenden die man in der mobs.yml Datei definiert hat.

Auf der vierten Zeile kommen alle Parameter hin:

1. Intervall: Alle X Sekunden spawnt ein Mob
2. Anzahl: X Mobs werden insgesamt gespawnt
3. Distanz: Nur wenn ein Spieler sich im Radius X befindet spawnen Mobs.

***

![Place Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/place.jpg)

An diesem Ort kann man Blöcke platzieren.

***

![Msg Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/msg.jpg)

Dies zeigt eine Nachricht, sobald sich jemand in der Nähe befindet.

1. Zeile: Die Id der Nachricht. Diese kann man in der config.yml definieren oder per /dxl msg
2. Zeile: Die Distanz ab welcher die Nachricht angezeigt wird

***

![Checkpoint Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/checkpoint.jpg)

Dies erstellt einen Checkpoint welcher aktiviert ist wenn man sich im Radius befindet (Zeile 3).
Falls man stirbt kommt man automatisch zum letzten Checkpoint, ansonsten zum Startpoint.

***

![Chest Sign](http://die-reiche-erethons.de/plugins/dungeonsxl/signs/chest.jpg)

Alle Kisten die rund um dieses Schild stehen, werden zu "Belohnungskisten". Falls man diese Kisten im Dungeon öffnet, wird der Inhalt dem "Belohnungsinventar" hinzugefügt welchen man erhält, falls man den Dungeon beendet.

***