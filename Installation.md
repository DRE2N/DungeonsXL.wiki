* Brewery.jar in den Plugins-Ordner kopieren
* Permissions festlegen
* Server starten
* Optional Aufwachpunkte festlegen
 
Die Config.yml wird beim Serverstart erstellt.

*Vor der ersten Releaseversion sollte nach jedem Update die Config.yml gelöscht und damit neu generiert werden!*

### Data.yml

Die data.yml beinhaltet alle gespeicherten Daten des Plugins und sollte nicht gelöscht oder verändert werden.

Beim ersten Serverstart wird eine Fehlermeldung darauf hinweisen, dass keine data.yml gefunden wurde. Diese Meldung kann ignoriert werden, da noch keine vorhanden ist und eine neue erstellt wird.

## Config

Die Config.yml enthält:

* Einstellungen
* Rezepte
* Wörter

Sie kann frei editiert werden und nach Belieben angepasst werden. Die Änderungen werden nach ausführen des Commands Reload oder nach einem Serverrestart übernommen

Alle Teile der Config sind kommentiert. Die Kommentare enthalten Erklärungen und Beispiele.

Die Bereits vorhandenen Rezepte, Wörter und Einstellungen sind gleichzeitig Beispiele, um z.B. eigene Rezepte zu erstellen.

**Rezepte**

Hier werden die Rezepte für die verschiedenen Tränke eingetragen. Es können bestehende Rezepte verändert, oder neue hinzugefügt werden. Dabei muss beachtet werden, dass alle Zutaten die verwendet werden ebenfalls in der darunterliegenden Kategorie "cooked" eingetragen werden müssen, um sie für den Kessel zugänglich zu machen.

Die Rezepte bestimmen alle Eigenschaften der entstehenden Tränke. Ob und wie lange sie reifen müssen, ihre Farbe, Effekte die beim Trinken wirken, den Alkoholgehalt, usw. Optionen die weggelassen werden, werden nicht verwendet, oder verwenden die Standardwerte. Wenn z.B. die Anzahl der Destilliervorgänge weggelassen wird, muss der Trank nicht destilliert werden.

Werden im Nachhinein Rezepte umbenannt, so kann es sein, dass vorhandene Tränke den neuen Namen erst nach erneutem Reifen/Brauen erhalten.

**Wörter**

Die Wörter sind eine Auflistung von Worten, Sätzen und Buchstaben, die je nach Alkoholisierung des Spielers seinen Chat beeinflussen und dort Wörter verändern. So kann z.B. jedes "a" in ein "b" geändert werden.

Auch hier können anhand der Erklärungen und Beispiele bestehende "Wörter" verändert oder hinzugefügt werden.