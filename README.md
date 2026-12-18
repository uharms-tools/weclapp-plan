# weclapp-plan

Eine Windows-Anwendung zur automatisierten Auftrags- und Fertigungsplanung auf Basis von Daten aus der weclapp ERP-API.<br><br>
<img src="https://github.com/user-attachments/files/36500655/screenshot.bmp" alt="Screenshot" width="400">


## 📋 Funktionen

* **Datenabruf:** Automatisierter Import von Auftragspositionen über die weclapp REST-API.
* Aufbereitung der Daten in Excel.
* **Einfache Installation:** Fertiger Windows-Installer (Python und evtl. fehlende Module werden nachinstalliert).


## 💻 Systemvoraussetzungen

* Windows 10 oder Windows 11 (64-Bit)
* Ein aktiver weclapp-Account mit API-Zugang (API-Token)
* Microsoft Excel
>[!CAUTION]
>Das Installationsprogramm enthällt **keine** Zugangsdaten. Diese müssen **vor** der Installation beim Administrator angefragt werden.


## 🛠️ Installation (Windows)

1. Lade die neueste **`setup.exe`** aus dem Bereich **[Releases](../../releases)** herunter.
2. Führe die `setup.exe` per Doppelklick aus und folge den Anweisungen des Installationsassistenten.
   *(Hinweis: Falls Windows SmartScreen eine Warnung anzeigt, klicke auf „Weitere Informationen“ und „Trotzdem ausführen“.)*
   Es werden zwei Verknüpfungen auf dem Desktop abgelegt. a) Fertigungsplan, b) Auftragspositionen
3. Beim ersten Start vom Fertigungsplan wird gefragt, ob fehlende Pythonmodule nachinstalliert werden dürfen.
4. Danach werden die vom Setup angegeben Zugangsdaten gelesen und mit einem neuen Master-Passwort (+Salt und SHA256) gesichert im Windows-Tresor abgelegt. Auf dem Rechner befinden sich dann nirgends ungeschützte Zugangsdaten.
5. Bei jedem Programstart wird dieses Master-Passwort zum auslesen der Zugangsdaten benötigt. 


## ⚙️ Konfiguration

* Bei der Installation wird nach dem Tenant sowie nach dem API-Token gefragt. Diese Daten beim Administrator anfragen.
* Auch wird nach einer Liste kon Kundennamen gefragt, die für den Fertigungsplan gegewählt werden sollen. Die Daten erhällt man zusammen mit den Zugangsdaten


## 🚀 Nutzung

Starte **Fertigungsplan** oder **Auftragsplan** über das Startmenü oder die Desktop-Verknüpfung.
Alternativ kann das Programm **`plan.pyw`** aus dem Installationsverzeichnis auch über die Konsole gestartet werden.
mit **`python plan.pyw -h`** bzw. **`python plan.pyw --help`** werden die verfügbaren Optionen angezeigt.
* Der Fertigungsplan erstellt eine Liste von Auftragspositionen bestimmter Kunden.
* Der Auftragsplan erstellt die gleiche Liste, jedoch von allen Kunden. Alternativ kann hier
  nach Kunden gefiltert werden, und auch Preise, Summen, Einzelfertigungszeiten und die jeweilige
  Gesamtzeit ein-/ausgeblendet werden.


## 📜 Hinweise für Entwickler

* **Sprache:** Python
* **Installer:** Erstellt mit Inno Setup


## 🔑 Lizenz & Drittanbieter-Abhängigkeiten

Dieses Projekt steht unter der **MIT-Lizenz** (siehe [LICENSE](LICENSE)).

### Automatisch installierte Abhängigkeiten
Beim ersten Start prüft das Skript, ob eine passende Python-Umgebung (`venv`) sowie benötigte Drittanbieter-Pakete vorhanden sind.
**Erst nach ausdrücklicher Zustimmung des Nutzers** werden fehlende Komponenten (wie Python sowie Pakete über `pip`, z. B. `openpyxl`, 
`requests`, `tzdata`, `keyring`, `Pillow` und `cryptography`) lokal heruntergeladen und eingerichtet.

Diese Drittanbieter-Komponenten sind nicht Teil dieses Repositories und unterliegen ihren jeweiligen eigenen Open-Source-Lizenzen 
(u. a. MIT, Apache 2.0, BSD-3-Clause und PSF-Lizenz).

