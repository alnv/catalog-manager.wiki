## Backend Modul erstellen

Catalog Manager finden Sie unter **System > Catalog Manager**. Wenn Sie den Catalog Manager öffnen, klicken Sie rechts oben auf **Neues Katalog anlegen**. Danach sollte sich eine neue Eingabemaske öffnen. Dort können Sie Ihr Backend Modul einstellen.


### Tabellen Einstellungen

**Modulname**
Bitte geben Sie Ihren Modulnamen ein. Dieser sollte möglichst kurz und knackig sein :)

**Tabelle**
Der eingegebene Name wird unverändert für den Namen der Datenbank Tabelle verwendet. Bitte vermeiden Sie Tabellen Bezeichnungen die mit _tl__ beginnen.

**Beschreibung**
Hier können Sie Ihr Backend Modul beschreiben auch die Beschreibung sollte möglichst kurz und knackig sein.

**Information**
Hier können Sie eine Zusatzinformation über Ihr Backend Modul eintragen. Diese Information sollte Ihnen bei der Auffindbarkeit des Moduls helfen.


### Ansicht Einstellungen

**Ansicht**
Es gibt 5 verschiedene Ansicht Typen:

* Keine Sortierung.
* Sortierung nach einem festem Feld
* Sortierung nach einem variablen Feld
* Darstellung der Kinddatensätze eines Elterndatensatzes. Diese Ansicht nur mit einer Elterntabelle möglich.
* Darstellung als Baum. Diese Ansicht ähnelt der Seitenstruktur Ansicht.

**Sortierung**
Die Felder anhand die Sortierung erfolgt, können Sie unter der Palette **Spalten Einstellungen > Felder** auswählen. Bitte beachten Sie, wenn Sie sich für eine Sortierung nach dem Datum entscheiden, müssen Sie unbedingt ein Feld vom Typ Datum auswählen.

**Kindtabellen**
Hier können Sie Ihrem Backend Modul eine oder mehrere Kindtabellen zuweisen.

**Elterntabelle**
Hier können Sie eine Elterntabelle für Ihre Tabelle auswählen. Bitte beachten Sie wenn Sie eine Elterntabelle zuweisen, können Sie dieses Modul nicht mehr in der Hauptnavigation anzeigen.

**Inhaltselemente verwenden**
Hier können Sie Ihrem Backend Modul Inhaltselemente ( tl_content ) zuweisen. Genauso wie Sie es vom Nachrichten oder Events Modul her kennen.


### Spalten Einstellungen

**Mehrere Spalten anzeigen**
Hier können Sie Ihre Datensätze in einer Tabellen Ansicht anzeigen. Genauso wie es bei Benutzern oder Mitglieder der Fall ist. Bei den **Felder** können Sie die entsprechenden Felder auswählen.

**Felder**
Hier können Sie ein oder mehrere Felder auswählen. Diese Felder werden für die Sortierung aber auch für die Tabellen Ansicht verwendet.

**Kopffelder**
Wenn diese Tabelle eine _Elterntabelle_ besitzt und bei den Ansicht Einstellungen wurde die Ansicht _Darstellung der Kinddatensätze eines Elterndatensatzes_ ausgewählt, können Sie Kopffelder auswählen. Dabei werden die Eltern Kopffelder bei den Kinddatensätzen angezeigt wie es bei dem Nachrichten oder dem Events Modul der Fall ist.

**Format**
Hier können Sie den ausgegeben Titel etwas individualisieren: `<span style="color:tomato">%s</span>`


### Navigation Einstellungen

**Als Back end Modul verwenden**
Ihr Backend Modul wird in der Contao Backend Hauptnavigation angezeigt. Diese Option funktioniert nicht mit einer Elterntabelle.

**Navigationsbereich**
Hier können Sie den Navigationsbereich auswählen.

**Position**
Hier können Sie die Position Ihres Backend Moduls auswählen.


### Operation Einstellungen

**Operationen**
Hier können Sie Ihren Datensätze Operatoren zuweisen.
* Verschieben
* Duplizieren
* Aus/Einblenden ( + Datensatz verstecken Palette wird hinzugefügt )


### Panel Einstellungen

**Panel**
Hier können wir die Contao typischen Backend Panel hinzufügen.

* Filter
* Suche
* Limit
* Sortierung