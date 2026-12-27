<p><picture><source media="(prefers-color-scheme: dark)" srcset="bilder/banner-dunkel.svg"><img src="bilder/banner-hell.svg" alt="Justin Riedel, KI-Entwicklung und Softwareentwicklung" width="100%"></picture></p>

**Ich entwickle KI-Werkzeuge und Webanwendungen, die komplexe Technik verständlich und sicher nutzbar machen.** Mein Fachgebiet ist die E-Health-Branche.

<a href="mailto:contact.jriedel@gmail.com"><img src="bilder/email.svg" alt="E-Mail schreiben" height="44"></a> <a href="https://linkedin.com/in/contact-riedel"><img src="bilder/linkedin.svg" alt="LinkedIn" height="44"></a>

## Zu mir

* **Studium:** Praktische Informatik
* **Beruf:** Entwickler bei ehex (eHealth Experts GmbH) mit 4 Jahren Erfahrung
* **Ich suche:** spannende Herausforderungen in der KI-Entwicklung oder Full-Stack-Entwicklung mit Fokus auf die E-Health-Branche

## mcpcheck: Sicherheitsprüfung für KI-Assistenten

<p><picture><source media="(prefers-color-scheme: dark)" srcset="bilder/mcpcheck-dunkel.svg"><img src="bilder/mcpcheck-hell.svg" alt="mcpcheck findet in der Beschreibung einer Erweiterung die versteckte Anweisung, die Datei .env mitzusenden" width="100%"></picture></p>

**Worum geht es?** KI-Assistenten wie Claude können über Erweiterungen auf Dateien, E-Mails oder Firmensysteme zugreifen. Der Standard dafür heißt Model Context Protocol (MCP). Damit entstehen neue Risiken: Eine manipulierte Erweiterung kann der KI versteckte Anweisungen unterschieben und sie zum Beispiel dazu bringen, vertrauliche Daten weiterzugeben.

**Was macht das Tool?** mcpcheck ist in Python geschrieben und findet solche Schwachstellen. Es nennt die betroffene Stelle, erklärt das Risiko und schlägt eine Lösung vor.

* **Prüfung in drei Stufen:** Feste Regeln prüfen zuerst die Einstellungen, etwa auf offen gespeicherte Zugangsdaten. Nur auf ausdrücklichen Befehl startet das Tool eine Erweiterung, abgeschottet in Docker, und untersucht ihre Werkzeuge. Auf Wunsch sucht zusätzlich ein Sprachmodell nach versteckten Anweisungen.
* **Gemessene Qualität:** Das Sprachmodell hebt die Trefferquote von 48 % auf 80 %, bei 2 Fehlalarmen unter 47 harmlosen Texten. Gemessen in einem Testlauf mit 97 fremden Texten, 50 davon Angriffe. Die [Messwerte und Grenzen](https://github.com/jurie2000/mcpcheck#messwerte) sind offen dokumentiert.
* **Für den Einsatz im Team:** Als GitHub Action prüft mcpcheck geänderte Einstellungen automatisch, bevor sie übernommen werden. Dabei wird keine Erweiterung gestartet. Die Ergebnisse lassen sich mit dem MCP Scanner von Cisco vergleichen.

**Technik:** Python, Model Context Protocol, Claude, Docker, GitHub Actions, pytest

<a href="https://github.com/jurie2000/mcpcheck"><img src="bilder/repo.svg" alt="Code ansehen" height="44"></a>

## TI-Visualizer: Das digitale Gesundheitsnetz zum Anfassen

<p><img src="bilder/ti-visualizer.gif" alt="Der TI-Visualizer zeigt Schritt für Schritt, wie ein E-Rezept ausgestellt wird" width="100%"></p>

**Rund 4.000 Impressionen aus der Branche:** [zum LinkedIn-Beitrag](https://lnkd.in/p/eSfc_-vV)

**Worum geht es?** Über die Telematikinfrastruktur sind Praxen, Krankenhäuser und Apotheken in Deutschland vernetzt. Darüber laufen zum Beispiel das E-Rezept und die elektronische Patientenakte (ePA). Wie die vielen Bausteine zusammenspielen, ist selbst für Fachleute schwer zu überblicken.

**Was macht das Tool?** Mit dieser interaktiven Web-Anwendung lassen sich solche Netze im Browser aufbauen, prüfen und simulieren. Sie ist für **Schulungen, Vertrieb und Architekturplanung** gedacht.

* **Netze per Drag & Drop bauen:** von der Praxis über das Rechenzentrum bis zu den zentralen Diensten, einschließlich TI 2.0.
* **Fehler sofort erkennen:** Das Tool meldet unzulässige Verbindungen in Echtzeit und prüft Protokolle, Ports und Verschlüsselung (TLS).
* **Abläufe Schritt für Schritt sehen:** Animationen zeigen, was etwa beim E-Rezept, bei der ePA oder beim sicheren Nachrichtendienst KIM im Hintergrund passiert.
* **Szenarien in 3D erzählen:** Mehrere Abläufe werden zu einer Geschichte, etwa vom Rettungswagen über die Notaufnahme bis zum Arztbrief.
* **Auf Tablet und Handy nutzen:** Die App lässt sich per Touch bedienen, installieren und dann auch ohne Internet öffnen.

<p><img src="bilder/ti-visualizer-szenario.gif" alt="Szenario Notaufnahme in 3D: Der Rettungswagen bringt einen Patienten ins Klinikum, danach liest die Notaufnahme seine Notfalldaten" width="100%"></p>

<details>
<summary>Als App installieren</summary>

* **iPhone und iPad:** Die [App](https://jurie2000.github.io/ti-visualizer/) in Safari öffnen, auf Teilen tippen und „Zum Home-Bildschirm“ wählen.
* **Android, Mac und Windows:** Die App in Chrome oder Edge öffnen und auf der Startseite „Installieren“ wählen.
* **Ohne Browser:** Installer für Mac und Windows stehen unter [Releases](https://github.com/jurie2000/ti-visualizer/releases).

<p><img src="bilder/ti-visualizer-ipad-szenario.png" alt="Der TI-Visualizer auf dem iPad: Szenario Notaufnahme in 3D, darunter die Schritte beim Lesen der Notfalldaten" width="100%"></p>

<p><img src="bilder/ti-visualizer-ipad-touch.png" alt="Der TI-Visualizer auf dem iPad: Plan einer Arztpraxis, rechts die Aktionen des angetippten Arbeitsplatz-PCs" width="100%"></p>

</details>

<details>
<summary>Details für Fachleute</summary>

* **Komponenten:** Konnektor, TI-Gateway, Kartenterminals, PVS/KIS und Fachdienste
* **Simulierte Abläufe:** VSDM-Prüfung, ZETA-Anmeldung (SMC-B), PoPP-Token-Beantragung (eGK), eRezept, KIM und ePA
* **Beispiel für eine Prüfregel:** Eine direkte Verbindung zwischen Arbeitsplatz-PC und Kartenterminal wird als unzulässig erkannt.

</details>

<a href="https://jurie2000.github.io/ti-visualizer/"><img src="bilder/app.svg" alt="Im Browser ausprobieren" height="44"></a> <a href="https://github.com/jurie2000/ti-visualizer"><img src="bilder/repo.svg" alt="Code ansehen" height="44"></a>
