## Catalog Filter Formular

Für die Filterung der Datensätze, benötigen wir einen Filter Formular. Dazu erstellen wir ein neues Frontend Modul **Catalog Filterformualr**.

### Allgemeine Einstellungen

**Pflichtfeld Katalog auswählen**
Als erstes müssen wir ein Katalog auswählen, da wir sonst keine Felder auswählen können.


### Felder Einstellungen

**Felder einblenden**
Als nächsten wählen wir Felder aus, welche wir in dem Filterformular benötigen.


### Formular Einstellungen

**changeOnSubmit aktivieren**
Hier können wir Felder einen _onChange_ Event zuweisen. Dabei wird die Seite immer neugeladen, wenn sich die Werte in den Eingabefeldern ändern.

**Filtereinstellungen zurücksetzen erlauben**
Damit erlauben wir den Seitenbesucher, die Filtereinstellungen über ein Link zurückzusetzen.

**Absende-Schaltfläche entfernen**
Damit können wir den Submit Button entfernen.

**Filter verstecken**
Wenn wir diese Einstellung aktivieren, verschwindet der gesamte Filterformular auf einer Detailansicht Seite.


### Weiterleitungs Einstellungen

Hier können wir eine Weiterleitungsseite zuweisen. Nach dem Filtern wird der Seitenbesucher auf eine andere Seite weitergeleitet.


### Template Einstellungen

Wir können jedem Eingabefeld ein individuelles Template zuweisen.


### Feldabhängigkeit Einstellungen

Hier können wir Eingabefelder erst einblenden, wenn ein bestimmter Eingabefeld ausgewählt ist.


## Filterformulare InsertTags

Wenn der Seitenbesucher seine Filterkriterien eingibt, werden die Filterkriterien nicht sofort von der Catalog Listenansicht erfasst. Die Filterkriterien können wir mit einem bestimmten InsertTags auslesen:
**{{CTLG_ACTIVE::_Feldname_}}**

Diese InsertTags können wir in die Wert **Spalte** von den **Taxonomies** eintragen.