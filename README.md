<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="bilder/banner-dunkel.svg">
    <img src="bilder/banner-hell.svg" alt="Justin Riedel. Ich mache komplexe Technik verständlich und sicher nutzbar. Daneben wechseln sich vier Projekte ab: TI Visualizer, eHealth Readiness-Check, mcpcheck und SpecRagify." width="100%">
  </picture>
</p>

**Ich entwickle KI-Werkzeuge und Webanwendungen, die komplexe Technik verständlich und sicher nutzbar machen.** Ich studiere Praktische Informatik und arbeite seit 4 Jahren als Entwickler bei ehex (eHealth Experts GmbH). Mein Fachgebiet ist die E-Health-Branche.

**Ich suche** spannende Herausforderungen in der KI-Entwicklung oder Full-Stack-Entwicklung mit Fokus auf die E-Health-Branche.

<p>
  <a href="mailto:contact.jriedel@gmail.com"><img src="bilder/email.svg" alt="E-Mail schreiben" height="44"></a>
  <a href="https://linkedin.com/in/contact-riedel"><img src="bilder/linkedin.svg" alt="LinkedIn" height="44"></a>
</p>

| Projekt | Was es macht | Technik | Stand |
| --- | --- | --- | --- |
| [**TI Visualizer**](#ti-visualizer) | Das digitale Gesundheitsnetz im Browser bauen, prüfen und simulieren | TypeScript, React, Three.js | [Live-Demo](https://jurie2000.github.io/ti-visualizer/) |
| [**Readiness-Check**](#ehealth-readiness-check) | Zeigt vor einem IT-Umstieg, was in Praxis oder Klinik noch fehlt | TypeScript, React, YAML-Regeln | [Live-Demo](https://jurie2000.github.io/ehealth-readiness/) |
| [**mcpcheck**](#mcpcheck) | Findet Sicherheitslücken in Erweiterungen für KI-Assistenten | Python, Docker, MCP | [Code](https://github.com/jurie2000/mcpcheck) |
| [**SpecRagify**](#specragify) | Liefert KI-Assistenten Fundstellen aus Spezifikationen, mit Quelle | Kotlin, Spring Boot, PostgreSQL | in Arbeit |

## TI Visualizer

**Das digitale Gesundheitsnetz zum Anfassen.** Über die Telematikinfrastruktur (TI) sind Praxen, Krankenhäuser und Apotheken in Deutschland vernetzt. Wie E-Rezept, Patientenakte und die vielen Bausteine dahinter zusammenspielen, ist selbst für Fachleute schwer zu überblicken. Der TI Visualizer macht es sichtbar, für Schulungen, Vertrieb und Architekturplanung.

<p align="center"><img src="bilder/ti-visualizer-szenario.gif" alt="Szenario Notaufnahme in 3D: Der Rettungswagen bringt einen Patienten ins Klinikum, danach liest die Notaufnahme seine Notfalldaten" width="100%"></p>

- **Bauen und prüfen:** Netze entstehen per Drag & Drop. Die App erklärt, warum eine Verbindung nicht zulässig ist.
- **Abläufe verfolgen:** Animationen zeigen Schritt für Schritt, was etwa beim E-Rezept im Hintergrund passiert.
- **Geschichten in 3D erzählen:** Szenarien führen zum Beispiel vom Rettungswagen über die Notaufnahme bis zum Arztbrief.
- **Überall nutzen:** Die App läuft auf Computer, Tablet und Handy, installiert auch ohne Internet.

**Unter der Haube:** Die App kommt ohne Server aus, Projekte bleiben auf dem Gerät, bis man sie selbst teilt. Regeln für Geräte und Verbindungen stehen mit Beleg im [Regelwerk](https://github.com/jurie2000/ti-visualizer/blob/main/docu/001-ti-visualizer-baukasten/regelwerk.md).

**Resonanz:** rund 4.000 Impressionen aus der Branche auf den [LinkedIn-Beitrag](https://lnkd.in/p/eSfc_-vV)

<p>
  <a href="https://jurie2000.github.io/ti-visualizer/"><img src="bilder/ausprobieren.svg" alt="TI Visualizer im Browser ausprobieren" height="44"></a>
  <a href="https://github.com/jurie2000/ti-visualizer"><img src="bilder/code-ti.svg" alt="Code des TI Visualizer ansehen" height="44"></a>
</p>

<details>
<summary><b>E-Rezept im Detail ansehen</b></summary>
<br>
<p align="center"><img src="bilder/ti-visualizer.gif" alt="Der TI Visualizer zeigt Schritt für Schritt, wie ein E-Rezept ausgestellt wird" width="100%"></p>
</details>

## eHealth Readiness-Check

**Vor dem IT-Umstieg wissen, was noch fehlt.** Neue Vorgaben wie TI-Gateway, ePA oder NIS-2 verlangen von Praxen und Kliniken große Umstellungen. Der Readiness-Check führt Berater und Kunden durch die richtigen Fragen und zeigt, ob Projektstart und Go-Live möglich sind.

<p align="center"><img src="bilder/readiness.gif" alt="Eine Antwort wird auf „Nein“ geändert: Der Go-Live wechselt sofort auf „Nicht startklar“, Ergebnis und Report zeigen die passende Maßnahme" width="100%"></p>

- **Sieben Themen, 205 Fragen:** vom TI-Gateway über FHIR und IT-Sicherheit bis zu KI im Gesundheitswesen, jeweils mit Quellen.
- **Plan statt Mängelliste:** Jede Lücke wird zur Maßnahme mit Verantwortlichen und spätestem Beginn.
- **Verbunden mit dem TI Visualizer:** Ein vorhandener Netzplan füllt das Profil vor.

**Unter der Haube:** Fragen und Regeln liegen als YAML vor, ein neues Thema braucht keine Änderung am Code. Antworten bleiben im Browser. Der Katalog ist fachlich und rechtlich noch nicht abgenommen.

<p>
  <a href="https://jurie2000.github.io/ehealth-readiness/"><img src="bilder/ausprobieren-readiness.svg" alt="Readiness-Check im Browser ausprobieren" height="44"></a>
  <a href="https://github.com/jurie2000/ehealth-readiness"><img src="bilder/code-readiness.svg" alt="Code des Readiness-Checks ansehen" height="44"></a>
</p>

## mcpcheck

**Sicherheitsprüfung für KI-Assistenten.** Assistenten wie Claude greifen über Erweiterungen auf Dateien, E-Mails oder Firmensysteme zu. Der Standard dafür heißt Model Context Protocol (MCP). Eine manipulierte Erweiterung kann der KI versteckte Anweisungen unterschieben. mcpcheck findet solche Stellen, erklärt das Risiko und schlägt eine Lösung vor.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="bilder/mcpcheck-dunkel.svg">
    <img src="bilder/mcpcheck-hell.svg" alt="mcpcheck findet in der Beschreibung einer Erweiterung die versteckte Anweisung, die Datei .env mitzusenden" width="100%">
  </picture>
</p>

- **Drei Stufen:** Feste Regeln prüfen die Einstellungen. Auf Befehl startet mcpcheck eine Erweiterung abgeschottet in Docker und untersucht ihre Werkzeuge. Auf Wunsch liest zusätzlich ein Sprachmodell mit.
- **Gemessen statt behauptet:** Das Sprachmodell hebt die Trefferquote von 48 % auf 80 %, bei 2 Fehlalarmen unter 47 harmlosen Texten. Die [Messwerte und Grenzen](https://github.com/jurie2000/mcpcheck#messwerte) sind offen dokumentiert.
- **Für Teams:** Als GitHub Action prüft mcpcheck geänderte Einstellungen, bevor sie übernommen werden.

<p>
  <a href="https://github.com/jurie2000/mcpcheck"><img src="bilder/code-mcpcheck.svg" alt="Code von mcpcheck ansehen" height="44"></a>
</p>

## SpecRagify

**Belegte Fundstellen aus Spezifikationen.** Die Vorgaben für das digitale Gesundheitsnetz verteilen sich auf sehr viele Dokumente. SpecRagify ist ein MCP-Server, über den KI-Assistenten darin suchen und jede Aussage mit Dokument, Version und Kapitel belegen.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="bilder/specragify-dunkel.svg">
    <img src="bilder/specragify-hell.svg" alt="Eine Frage an die KI führt zur passenden Stelle im Originaldokument. Die Antwort nennt Dokument, Version und Kapitel. Gemessen: 88 statt 45 Prozent richtige Kernaussagen, 13 statt 79 Sekunden je Frage, 61 Prozent weniger Ausgabe-Tokens, 20 Prozent weniger Kosten." width="100%">
  </picture>
</p>

**Fast doppelt so viele richtige Aussagen in einem Sechstel der Zeit:** Verglichen wurde Claude mit SpecRagify und Claude mit Web-Recherche an 55 Fragen, überwiegend zu Konnektor und Kartenterminal, in einem Lauf je Seite am 22.12.2026. Die Eingabe-Tokens liegen mit SpecRagify 17 % höher, die Kosten sind rechnerisch.

**Technik:** Kotlin, Spring Boot, PostgreSQL mit pgvector, lokale Einbettungen mit Ollama

*In Arbeit, der Code ist noch nicht öffentlich.*
