# Hi, ich bin [Dein Name] 👋

**Softwareentwickler mit Fokus auf Digital Health, Telematikinfrastruktur (TI) & KI-Integration**  
Ich entwickle praxisnahe Softwarelösungen, die komplexe technische Standards wie die deutsche Telematikinfrastruktur (inkl. TI 2.0) verständlich, visualisierbar und für moderne AI Agents nutzbar machen.

[![GitHub](https://img.shields.io/badge/GitHub-jurie2000-181717?style=for-the-badge&logo=github)](https://github.com/jurie2000)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vernetzen-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/DEIN-LINKEDIN)
[![E-Mail](https://img.shields.io/badge/Kontakt-E--Mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:deine@email.de)

---

### 🚀 Ausgewählte Projekte

#### 1. TI-Visualizer – Interaktives Simulations- & Architektur-Tool für die Telematikinfrastruktur
Eine interaktive Web-Applikation zur Modellierung, Validierung und Echtzeit-Simulation von TI-Infrastrukturen – entwickelt für **technische Schulungen, Vertrieb und Architekturplanung**.

* **Was das Tool besonders macht:**
  * **Drag & Drop Topologie-Builder:** Aufbau kompletter Infrastrukturen über Zonen hinweg (Praxis, Rechenzentrum, TI-Dienste & TI 2.0) mit Komponenten wie Konnektor, TI-Gateway, Kartenterminals, PVS/KIS und Fachdiensten.
  * **Live-Plausibilitäts- & Sicherheitsprüfung:** Erkennt unzulässige Verbindungen (z. B. direkte Verbindung zwischen Arbeitsplatz-PC und Kartenterminal) in Echtzeit und prüft Protokolle, Ports sowie TLS-Konfigurationen.
  * **Animierte Prozess-Simulationen:** Schrittweise Visualisierung komplexer Abläufe wie **VSDM-Prüfung**, **ZETA-Anmeldung (SMC-B)**, **PoPP-Token-Beantragung (eGK)**, **eRezept**, **KIM** und **ePA**.
* **Links:** [💻 Zum Repository (`jurie2000/ti-visualizer`)](https://github.com/jurie2000/ti-visualizer)

<!-- WICHTIG: Ziehe deine Video-Datei (video_1.mov / .mp4) im GitHub-Editor per Drag & Drop genau an diese Stelle! -->
[HIER DEIN VIDEO PER DRAG & DROP IN GITHUB EINFÜGEN]

---

#### 2. TI-Regelwerk – RAG-System & MCP-Server für AI Agents
Ein spezialisiertes Retrieval-Augmented-Generation-System (RAG) mit integriertem **Model Context Protocol (MCP) Server**, das Spezifikationen, Fachinformationen und Regelwerke der Telematikinfrastruktur strukturiert und faktenbasiert für KI-Agenten bereitstellt.

* **Was das System löst:**
  * **Kein Halluzinieren bei TI-Spezifikationen:** Bereitet komplexe gematik-Regelwerke, Sicherheitsvorgaben und Schnittstellen-Fakten so auf, dass LLMs und AI Agents präzise, verifizierbare Antworten liefern.
  * **Nahtlose Agent-Integration via MCP:** Ermöglicht KI-Assistenten (wie Claude Desktop, Cursor oder eigenen Agent-Workflows) den direkten Zugriff auf aktuelles TI-Domänenwissen als Tool.
* **Links:** [💻 Zum Repository (`jurie2000/ti-regelwerk`)](https://github.com/jurie2000/ti-regelwerk)

```mermaid
graph LR
    A[TI-Spezifikationen & Regelwerke] --> B[Chunking & Embedding Pipeline]
    B --> C[(Vektordatenbank / Knowledge Base)]
    C <--> D[MCP Server & RAG Engine]
    D <--> E[AI Agents / LLMs]
    style D fill:#1f6feb,stroke:#fff,stroke-width:2px,color:#fff
