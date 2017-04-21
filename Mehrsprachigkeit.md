## Mehrsprachige Datensätze

Diese Beispiel Konfiguration basiert auf das **Büroartikel Modul** aus der [Demo Seite](http://catalog-manager-demo.alexandernaumov.de/buroartikel.html) des Catalog Managers. Backend Zugangsdaten gibt es [hier](http://catalog-manager-demo.alexandernaumov.de).

### Schritt 1
Wir erstellen zwei Tabellen. Eines für die Datensätze und das andere für die Sprachen
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-1.png)

### Schritt 2
Wir verknüpfen die Tabellen miteinander. Die Tabelle mit den Datensätzen bekommen die Tabelle für die Sprachen als Elterntabelle zugewiesen und die Sprachen Tabelle bekommt die Datensatz Tabelle als Kind Tabelle. 
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-2.png)

### Schritt 3
Wir erstellen für die Sprachen Tabelle ein Feld Sprache. Das Eingabefeld kann von Typ Select-Menü sein. Dieser soll eine Auswahlliste von Sprachen zu verfügung stellen. Die Sprachen sollen im ISO-kürzel hinterlegt werden.
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-3.png)

### Schritt 4
Wir verwenden die Sprachen Tabelle als Backend Modul und erstellen ein Datensatz als Hauptsprache und merken uns die ID
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-4.png)

### Schritt 5
Wir erstellen für die Datensatz Tabelle ein Fallback Eingabefeld. Dabei handelt es sich um ein Select-Menü mit einer Datenbank Auswahlliste von allen Datensätzen. Bei Taxonomies/Filter filtern wir die Fallback Datensätze nach der Hauptsprache. Wir wählen den Feld _Elternelement [pid]_ und den Operator _Gleich_ aus. Die zugvorgemerkte ID übergeben wir in die Wert Spalte.
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-5.png)

### Schritt 6
Als nächstes müssen wir den changelanguage Modul aktivieren. Dazu gehen wir zu den Datensätzen Tabelle Einstellungen und aktivieren **Sprachwechsler Modul verwenden** aus. Wir übergeben unser Fallback und das Sprachen Feld. Die Sprache beziehen wir aus der Eltern Tabelle.
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-6.png)

### Schritt 7
Als letztes müssen wir auf der Detailseite der Datensätze die Einträge übersetzen. Dazu gehen wir zu der Seitenstruktur und wählen die Detailseite aus und aktivieren bei den Einstellungen **Einträge übersetzen**. Dort übergeben wir die Datensatz Tabelle.
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/mehrsprachigkeit/step-7.png)