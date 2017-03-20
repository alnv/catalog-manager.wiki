
## Catalog Manager installieren

Der Catalog Manager unterstützt Contao 3.5 und Contao 4.3. Hier können Sie nachlesen wie Sie den Catalog Manager installieren.

### Catalog Manager für Contao 3.5
Gehen Sie in das Contao Backend ( /contao ) und klicken Sie auf **Erweiterungskatalog**. Danach geben Sie einfach **Catalog Manager** in das Suchfeld ein.

### Catalog Manager für Contao 4.3

* Laden Sie die aktuellste Catalog Manager Version herunter.
* Entpacken Sie die .zip Datei und benennen Sie den dort enthaltenden Ordner zu **catalog-manager** um
* Kopieren Sie den **catalog-manager** Ordner in Ihr **system/modules/** Verzeichnis, welches sich in Ihrem Contao Projekt befindet
* Öffnen Sie die **app/AppKernel.php** und fügen Sie folgenden Code: `new Contao\CoreBundle\HttpKernel\Bundle\ContaoModuleBundle( ('catalog-manager'), $this->getRootDir() )` an das Ende des $bundles Array's ein
* Leeren Sie Ihren Cache: `./bin/console cache:clear --env=prod` ( Terminal Befehl )
* Öffnen Sie das **Install-Tool** ( contao/install ) in Ihren Browser und installieren Sie alle nötigen Tabellen und Spalten.

Weiter geht es mit den [Grundlagen >>](https://github.com/alnv/catalog-manager/wiki/Grundlagen)