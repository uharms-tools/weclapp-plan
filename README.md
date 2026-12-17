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

## ⚙️ Konfiguration

* Bei der Installation wird nach dem Tenant sowie nach dem API-Token gefragt. Diese Daten beim Administrator anfragen.
  Bei ersten Start des Programms werden die Zugangsdaten mit einem vom Benutzer einzugebenem Passwort verschlüsselt 
  und im Windows-Tresor abgelegt. Bei jedem Programmstart wird dann dieses  Passwort zur Entschlüsselung der Zugangsdaten
  benötigt.

## 🚀 Nutzung

Starte **Fertigungsplan** oder **Auftragsplan** über das Startmenü oder die Desktop-Verknüpfung.
Alternativ kann das Programm **`plan.pyw`** aus dem Installationsverzeichnis auch über die Konsole gestartet werden.
mit **`python plan.pyw -h`** bzw. **`python plan.pyw --help`** werden die verfügbaren Optionen angezeigt.
* Der Fertigungsplan erstellt eine Liste von Auftragspositionen bestimmter Kunden.
* Der Auftragsplan erstellt die gleiche Liste, jedoch von allen Kunden. Alternativ kann hier
  nach Kunden gefiltert werden, und auch Preise, Summen, Einzelfertigungszeiten und die jeweilige
  Gesamtzeit ein-/ausgeblendet werden.

---

### Hinweise für Entwickler

* **Sprache:** Python
* **Installer:** Erstellt mit Inno Setup
