## Frontend Filterung

Diese Beispiel Konfiguration basiert auf das **Immobilien Modul** aus der [Demo Seite](http://catalog-manager-demo.alexandernaumov.de/immobilien.html) des Catalog Managers. Backend Zugangsdaten gibt es [hier](http://catalog-manager-demo.alexandernaumov.de).

### Step 1 > Filterformular erstellen
Als ersten benötigen wir ein Frontend Modul vom Modultyp **Catalog Filterformular**. Dort müssen wir einen unserer Backend Module auswählen. Aus diesem Backend Modul werden alle möglichen Formular Felder automatisch erzeugt.

![Filterformular erstellen](http://catalog-manager.alexandernaumov.de/files/media/frontend-filterung/step-1.png)

### Step 2 > Formular Felder

Jetzt können wir Formular Felder für unser Filterformular auswählen. Nur ausgewählte Formular Felder werden für den Besucher sichtbar.

![Filterformular erstellen](http://catalog-manager.alexandernaumov.de/files/media/frontend-filterung/step-2.png)

### Step 3 > Formular Einstellungen

1. **Change on submit**: Bei Eingabefeld Änderungen wird die Seite aktualisiert.
2. **Filtereinstellungen zurücksetzen erlauben**: Hier wird ein Filtereinstellungen zurücksetzen Link erzeugt, womit der Besucher seine Filter Einstellungen wieder löschen kann.
3. **Submit-Button entfernen**: Hier können wir den Absenden-Button aus dem Formular entfernen.
4. **Filter verstecken**: Wenn die Detailansicht aktiv ist, verschwindet das Filterformular.

![Filterformular erstellen](http://catalog-manager.alexandernaumov.de/files/media/frontend-filterung/step-3.png)

Die **Change on submit** Einstellung wird oftmals mit den **Feldabhängigkeit Einstellungen** verwendet. Wir können damit am Anfang nur ein einziges Eingabefeld einblenden und mit jeder Auswahl neue Felder hinzufügen.

Bei dem **Feldabhängigkeit Einstellungen** müssen wir nur definieren von welchem Aktivem Feld ein Feld abhängig ist.

![Filterformular erstellen](http://catalog-manager.alexandernaumov.de/files/media/frontend-filterung/step-3.1.png)

Das war es schon mit den Filterformular. Jetzt müssen wir nur unsere Listenansicht entsprechen konfigurieren.

### Step 4 > Listenansicht konfigurieren

Wir öffnen die **Taxonomy Einstellungen Palette** und fügen alle Felder hinzu anhand denen wir die Liste filtern wollen. 

**Operatoren**
- **Gleich**: Prüft in der Tabelle ob ein Wert gleich ist.
- **Größer**: Prüft in der Tabelle ob eine Zahl größer ist.
- **Größer gleich**: Prüft in der Tabelle ob eine Zahl größer oder gleich ist.
- **Kleiner**: Prüft in der Tabelle ob eine Zahl kleiner ist.
- **Kleiner gleich**: Prüft in der Tabelle ob eine Zahl kleiner oder gleich ist.
- **Ungleich**: Prüft in der Tabelle ob ein Wert ungleich ist.
- **IN**: Prüft die Tabelle nach bestimmten Werten.
- **BETWEEN**: Prüft die Tabelle nach einem bestimmten Zahlenbereich.
- **FIND_IN_SET**: Prüft die Tabelle nach exakten Werten.
- **REGEXP**: Prüft die Tabelle nach ungefähren Werten.

Folgende Operatoren können für multiple Anfragen verwendet werden: **IN**, **FIND_IN_SET**, **REGEXP**. **Multiple Werte** können Komma getrennt übergeben werden. z.B _item1,item2,item3_

In die **Wert** Spalte werden die Werte übergeben, nach denen es gesucht werden soll.

### Filterformular Werte auslesen

Mit dem **{{CTLG_ACTIVE::*}}** InsertTag können wir die Werte aus dem Filterformular auslesen und der Listenansicht Filterung übergeben.

![Filterformular erstellen](http://catalog-manager.alexandernaumov.de/files/media/frontend-filterung/step-4.png)