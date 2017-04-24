## Umkreissuche konfigurieren

Diese Beispiel Konfiguration basiert auf das **Freizeitparks Modul** aus der [Demo Seite](http://catalog-manager-demo.alexandernaumov.de/freizeitparks.html) des Catalog Managers. Backend Zugangsdaten gibt es [hier](http://catalog-manager-demo.alexandernaumov.de).

### Schritt 1 > Backend Modul erstellen

Als erstes erstellen wir ein Backend Modul. In diesem Beispiel verwende ich ein Beispiel mit Deutschlands Freizeitparks. 

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-1.png)

### Schritt 2 > Eingabefelder für Koordinatenermittlung 

Jetzt müssen wir unserem Freizeitpark Modul zwei Eingabefelder hinzufügen. Einmal **Latitude und Longitude**. Diese können ganz gewöhnliche Textfelder sein. 

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-2.png)
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-2.1.png)
![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-2.2.png)
Danach benötigen wir weitere Eingabefelder für die Adresse. Entweder erstellen wir ein Eingabefeld, indem wir die vollständige Adresse hinterlegen oder wir erstellen mehrfache Adressfelder. Diese Adressfelder können auch Textfelder sein.

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-2.3.png)

### Schritt 3 > Koordinatenermittlung aktivieren

Als nächstes müssen wir die Latitude und Longitude Eingabefelder für die Koordinatenermittlung freigeben. Dazu öffnen wir wieder die Backend Einstellungen von unserem Freizeitpark Modul und öffnen die **Geo-Einstellungen** Palette. Dort übergeben wir Latitude und Longitude Eingabefelder.

Je nachdem wie wir uns entschieden haben, ob wir mehrere Felder oder nur ein Feld haben, übergeben wir auch unsere Adressfelder.

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-3.png)

### Schritt 4 > Datensätze einfplfegen

Wir erstellen einige Datensätze bzw. Freizeitparks.

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-4.png)

### Schritt 5 > Listenansicht erstellen

Wir können jetzt das Frontend Modul **Catalog Listenansicht** erstellen. Danach wählen wir unser Backend Modul aus. In meinem Fall das Freizeitpark Modul. Dort müssen wir nur noch die **Umkreissuche aktivieren**. Dazu öffnen wir die **Umkreissuche-Einstellungen** Palette und aktivieren die entsprechende Checkbox.

Als letztes wählen wir noch einmal die Latitude und Longitude Eingabefelder aus. Optional können wir ein Land auswählen.

Die Listenansicht können wir nun über ein Inhaltselement auf der Seite einbinden.

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-5.png)

### Schritt 6 > Filterformular erstellen & einbinden

Als letztes benötigen wir unser **Filterformular**. Dabei können wir den Formulargenerator von Contao nutzen. 

In den Formular Einstellungen müssen wir die **Übertragungsmethode** auf **GET** einstellen. Die restlichen Einstellungen sind jedem selbst überlassen. 

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-6.png)

Kommen wir zu den Formularfeldern. Bei den Eingabefelder gibt es auch keine großen Einschränkungen. Das einzige was wir beachten müssen ist die Feldname Konvention:

- **rs_pstl** => Postleitzahl Eingabefeld
- **rs_cty** => Stadt Eingabefeld
- **rs_strt** => Sraße Eingabefeld
- **rs_strtn** => Straßennummer Eingabefeld
- **rs_cntry** => Land Eingabefeld

Wenn wir die Feldnamen richtig zuordne, sollte die Umkreissuche funktionieren.  Der Filterformular muss nur noch im Frontend auf der selben Seite wie die Listenansicht eingebunden werden.

![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-6.1.png)

Mit dem **{{CTLG_ACTIVE::*}}** können wir die aktiven Felder auslesen.

### Schritt 7 > Distanz ermitteln

Im Filterformular erstellen wir ein Eingabefeld für die Distanz. Feldtyp spielt keine Rolle. Wichtig ist das wir bei dem Feldnamen **rs_dstnc**


![Catalog Manager Filterung](http://catalog-manager.alexandernaumov.de/files/media/umkreissuche/step-7.png)