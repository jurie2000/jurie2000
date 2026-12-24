# Hi, ich bin Justin Riedel 👋

**Softwareentwickler mit Fokus auf KI-Integration, IT-Sicherheit für KI-Systeme und Digital Health**

Ich entwickle Werkzeuge, die komplexe Technik verständlich und sicher nutzbar machen: von KI-Assistenten auf Basis großer Sprachmodelle (LLMs) bis zur Telematikinfrastruktur (TI), dem digitalen Netz des deutschen Gesundheitswesens.

[![GitHub](https://img.shields.io/badge/GitHub-jurie2000-181717?style=for-the-badge&logo=github)](https://github.com/jurie2000)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vernetzen-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/contact-riedel)
[![E-Mail](https://img.shields.io/badge/Kontakt-E--Mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact.jriedel@gmail.com)

---

### 👤 Zu mir

* **Studium:** Praktische Informatik
* **Beruf:** Entwickler bei ehex (eHealth Experts GmbH) mit 4 Jahren Erfahrung
* **Ich suche:** spannende Herausforderungen in der KI-Entwicklung oder Full-Stack-Entwicklung mit Fokus auf die E-Health-Branche

---

### 🚀 Ausgewählte Projekte

#### 1. mcpcheck – Sicherheitsprüfung für KI-Assistenten

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LLM Security](https://img.shields.io/badge/LLM-Security-B91C1C?style=flat-square)
![Lizenz MIT](https://img.shields.io/badge/Lizenz-MIT-555555?style=flat-square)

**Worum geht es?** KI-Assistenten wie Claude können über Erweiterungen auf Dateien, E-Mails oder Firmensysteme zugreifen. Der Standard dafür heißt Model Context Protocol (MCP). Damit entstehen neue Risiken: Eine manipulierte Erweiterung kann der KI versteckte Anweisungen unterschieben und sie zum Beispiel dazu bringen, vertrauliche Daten weiterzugeben.

**Was macht das Tool?** mcpcheck ist in Python geschrieben und findet solche Schwachstellen. Es nennt die betroffene Stelle, erklärt das Risiko und schlägt eine Lösung vor.

* **Prüfung in drei Stufen:** Feste Regeln prüfen zuerst die Einstellungen, etwa auf offen gespeicherte Zugangsdaten. Nur auf ausdrücklichen Befehl startet das Tool eine Erweiterung, abgeschottet in Docker, und untersucht ihre Werkzeuge. Auf Wunsch sucht zusätzlich ein Sprachmodell nach versteckten Anweisungen.
* **Gemessene Qualität:** Das Sprachmodell hebt die Trefferquote von 48 % auf 80 %, bei 2 Fehlalarmen unter 47 harmlosen Texten. Gemessen in einem Testlauf mit 97 fremden Texten, 50 davon Angriffe. Die [Messwerte und Grenzen](https://github.com/jurie2000/mcpcheck#messwerte) sind offen dokumentiert.
* **Für den Einsatz im Team:** Als GitHub Action prüft mcpcheck geänderte Einstellungen automatisch, bevor sie übernommen werden. Dabei wird keine Erweiterung gestartet. Die Ergebnisse lassen sich mit dem MCP Scanner von Cisco vergleichen.

**Technik:** Python, Model Context Protocol, Claude, Docker, GitHub Actions, pytest

[💻 Zum Repository](https://github.com/jurie2000/mcpcheck)

---

#### 2. TI-Visualizer – Das digitale Gesundheitsnetz zum Anfassen

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Digital Health](https://img.shields.io/badge/Digital-Health-0F766E?style=flat-square)

> 📈 **Rund 4.000 Impressionen aus der Branche:** [zum LinkedIn-Beitrag](https://www.linkedin.com/feed/update/urn:li:activity:7525810978425323520/)
>
> ▶️ **Direkt ausprobieren:** [TI-Visualizer im Browser öffnen](https://jurie2000.github.io/ti-visualizer/)

**Worum geht es?** Über die Telematikinfrastruktur sind Praxen, Krankenhäuser und Apotheken in Deutschland vernetzt. Darüber laufen zum Beispiel das E-Rezept und die elektronische Patientenakte (ePA). Wie die vielen Bausteine zusammenspielen, ist selbst für Fachleute schwer zu überblicken.

**Was macht das Tool?** Mit dieser interaktiven Web-Anwendung lassen sich solche Netze im Browser aufbauen, prüfen und simulieren. Sie ist für **Schulungen, Vertrieb und Architekturplanung** gedacht.

* **Netze per Drag & Drop bauen:** von der Praxis über das Rechenzentrum bis zu den zentralen Diensten, einschließlich TI 2.0.
* **Fehler sofort erkennen:** Das Tool meldet unzulässige Verbindungen in Echtzeit und prüft Protokolle, Ports und Verschlüsselung (TLS).
* **Abläufe Schritt für Schritt sehen:** Animationen zeigen, was etwa beim E-Rezept, bei der ePA oder beim sicheren Nachrichtendienst KIM im Hintergrund passiert.

<details>
<summary>Details für Fachleute</summary>

* **Komponenten:** Konnektor, TI-Gateway, Kartenterminals, PVS/KIS und Fachdienste
* **Simulierte Abläufe:** VSDM-Prüfung, ZETA-Anmeldung (SMC-B), PoPP-Token-Beantragung (eGK), eRezept, KIM und ePA
* **Beispiel für eine Prüfregel:** Eine direkte Verbindung zwischen Arbeitsplatz-PC und Kartenterminal wird als unzulässig erkannt.

</details>

[💻 Zum Repository](https://github.com/jurie2000/ti-visualizer)

https://github.com/user-attachments/assets/91361a7b-ff06-4d15-9ea6-1ec76966ad4a
