## Anleitung 1: Die erste Anwendung

Diese Anleitung soll einen Überblick über die Erstellung einer App für die Community-Firmware für den TXT-Controller geben.

Jede Anwendung besteht aus mindestens drei Dateien:
 * Dem Programmcode selbst, meistens ein Python-Skript, kann aber auch jegliche andere vom TXT unterstützte ausführbare Datei sein. Dadurch, dass [Python](https://www.python.org) die Standardsprache für die Community-Firmware ist, wird diese Anleitung ebenfalls Python benutzen.
 * Eine Manifest-Datei, welche zusätzliche Informationen über die Anwendung enthält, wie zum Beispiel den Anzeigenamen, den Autor und den Namen der auszuführenden Datei (also dem Programmcode)
 * Ein App-Bild. Dieses Bild sollte mit 64x64 Pixeln aufgelöst sein und im PNG-Format vorliegen. Dieses wird sowohl auf dem Startbildschirm des TXT als auch auf der Weboberfläche verwendet.


### Das Programm

Die Anwendung kann jedes Skript oder Binärdatei sein, die der TXT-Controller ausführen kann. Durch den Start einer Anwendung über das Startmenü auf dem TXT-Display erwartet der Benutzer eine visuelle Rückmeldung, weshalb die Anwendung eine minimalistische Benutzerschnittstelle besitzen sollte. Aktuell verwenden alle Anwendungen das [QT4-Framework](https://www.riverbankcomputing.com/software/pyqt/download) für deren Interfaces, so auch folgendes Anwendungsbeispiel, welche eine minimale Python-Anwendung mit einem Fenster im TXT-Stil öffnet:
```
#! /usr/bin/env python3
# -*- coding: utf-8 -*-
#
import sys
from TouchStyle import *

class FtcGuiApplication(TouchApplication):
    def __init__(self, args):
        TouchApplication.__init__(self, args)

        # create the empty main window
        w = TouchWindow("Test")
        w.show()
        self.exec_()        

if __name__ == "__main__":
    FtcGuiApplication(sys.argv)
```
Diese Datei speichert man am besten unter dem Namen "Test.py" ab.
Dieses Beispiel erstellt eine neue Unterklasse der TxtApplication-Klasse welche über den Touch-Style importiert wurde. Außerdem erstellt es ein Fenster mit dem Titel „Test“, zeigt dieses Fenster auf dem Display und „überlässt“ den Rest der Ausführung dem Fenster, sodass der Benutzer mit der Anwendung bis zum schließen interagieren kann.

### Das Manifest

Die Manifest-Datei ist eine einfache Textdatei, welche einige weiterführende Informationen über die Anwendung beherbergt, wie den Name, die Kategorie etc.
Eine Beispielhafte Datei sieht wie folgt aus:
```
[app]
name: Test
category: Tests
author: Joe Developer
icon: icon.png
desc: TXT app tutorial #1
url: https://github.com/ftCommunity/ftcommunity-TXT/wiki/FTC-FW-App-Tutorial-1
exec: test.py
managed: yes
uuid: 191fe5a6-313b-4083-af65-d1ad7fd6d281
version: 1.0
firmware: 0.9
```
Die Pflichtfelder sind der Name der Anwendung, das Icon, die Beschreibung, die eindeutige Identifikationsnummer und die Angabe ob eine grafische Unterstützung mit Python vorhanden ist. (name, icon, desc, exec, uuid, managed)
 * **name** Legt den Anzeigenamen der App im Startmenü und in der Weboberfläche fest. Diese Beschriftung sollte so kurz sein, dass sie unter das Anwendungsbild passt. (_5-15 Zeichen_)
 * **icon** gibt den Dateiname des Vorschaubildes an 
 * **desc** beschreibt kurz die Funktionen der App, diese kann in der **Weboberfläche** eingesehen werden.
 * **uuid** ist die [eindeutige Identifikationsnummer](https://de.wikipedia.org/wiki/Universally_Unique_Identifier) der App. Eine solche ID kann über Onlinedienste wie diesen https://www.famkruithof.net/uuid/uuidgen generiert werden.
 * **managed** ist aktuell unbenutzt, sollte jedoch auf „yes“ gesetzt werden, denn dieser Parameter gibt an, ob die Benutzeroberfläche das Python [QT4-Framework](https://www.riverbankcomputing.com/software/pyqt/download) benützt benutzt.
 * **version** gibt die aktuelle Version der App selbst an, sodass aktualisierte Versionen von alten unterschieden werden können.
 * **firmware** ist die unterstützte Versionsnummer der Firmware, also die Version, die mit dem TXT getestet wurde.
Einige Optionale Parameter sind zum Beispiel:
 * **category**: Damit können Apps zur Übersicht in Kategorien eingeordnet werden.
 * **author**: Über diesen Parameter lässt sich der Name des Autors festlegen
 * **url**: Damit kann man zum Beispiel auf die Webseite der App selbst oder zu einer anderen Website geleitet werden.
 * **set**: Damit kann man sein Programm einem bestimmten Set zuordnen, zum Beispiel „524328 ROBOTICS TXT Discovery Set“
 * **model**: Damit lässt sich das Modell genauer spezifizieren, am besten in Kombination mit der Set-Angabe.

**Diese Datei muss unter dem Namen [`manifest`](https://raw.githubusercontent.com/ftCommunity/ftcommunity-apps/master/packages/app_tutorial_1/manifest) gespeichert werden. Wichtig ist dabei, dass keine Dateiendung angefügt wird.**

### Icon
Das Icon kann in jedem JPG oder PNG-Format mitgegeben werden, es sollte allerdings die Auflösung von 64x64 Pixeln besitzen.  Unter anderem kann man das Programm Inkscape verwenden, weil dieses SVG-Dateien in PNG-Dateien umwandeln kann, generell funktioniert dies aber mit jedem anderen gängingen Bildbearbeitungsprogramm.

### Verpacken
Um die drei erstellten Dateien dem TXT zu übergeben müssen diese in ein ZIP-Archiv gepackt werden, dabei sollte jedes Programm funktionnierten, zum Beispiel [7-Zip](http://www.7-zip.de/download.html). Allerdings müssen die Dateien direkt im ZIP-Archiv liegen und nicht in einem Unterodner etc.
### Hochladen zum TXT
Abschließend lädt man das erstellte Verzeichnis über die Weboberfläche des TXT hoch. Dazu benutzt man im Abschnitt „App Upload“ den Dateidialog und bestätigt die Auswahl mit dem **„Upload“-Button**.

![tut1_img1.jpg](https://github.com/ftCommunity/ftcommunity-TXT/wiki/tut1_img1.jpg)

Die App ist nach einem Ladebildschirm fertig installilert und kann dann über das Startmenü des TXT gestartet werden. Die App sollte dann so wie im nachgehenden Beispiel aussehen:

![tut1_img4.jpg](https://github.com/ftCommunity/ftcommunity-TXT/wiki/tut1_img4.jpg)