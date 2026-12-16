# weclapp-plan

Eine Windows-Anwendung zur automatisierten Auftrags- und Fertigungsplanung auf Basis von Daten aus der weclapp ERP-API.

## 📋 Funktionen

* **Datenabruf:** Automatisierter Import von Kunden- und Fertigungsaufträgen über die weclapp REST-API.
* **Aufbereitung der Daten in Excel.
* **Einfache Installation:** Fertiger Windows-Installer (Python und evtl. fehlende Module werden nachinstalliert).

## 💻 Systemvoraussetzungen

* Windows 10 oder Windows 11 (64-Bit)
* Ein aktiver weclapp-Account mit API-Zugang (API-Token)
* Microsoft Excel

## 🛠️ Installation (Windows)

1. Lade die neueste **`setup.exe`** aus dem Bereich **[Releases](../../releases)** herunter.
2. Führe die `setup.exe` per Doppelklick aus und folge den Anweisungen des Installationsassistenten.
   *(Hinweis: Falls Windows SmartScreen eine Warnung anzeigt, klicke auf „Weitere Informationen“ und „Trotzdem ausführen“.)*

## ⚙️ Konfiguration

* **Bei der Installation wird nach dem Tenant sowie nach dem API-Token gefragt. Diese Daten beim Administrator anfragen.
* **Bei ersten Start des Programms werden diese Daten mit einem vom Benutzer einzugebenem Passwort verschlüsselt im
* **Windows-Tresor abgelegt. Bei jedem Programmstart wird dann dieses  Passwort zur Entschlüsselung der Zugangsdaten
* **benötigt.

## 🚀 Nutzung

Starte **weclapp-plan** über das Startmenü oder die Desktop-Verknüpfung.

---

### Hinweise für Entwickler

* **Sprache:** Python
* **Installer:** Erstellt mit Inno Setup
