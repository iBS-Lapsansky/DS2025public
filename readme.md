# Bachelor-Themenvorschläge: Agentic AI im SAP-Umfeld

Willkommen! Dieses Repository enthält die Vorschläge für zwei Bachelorarbeiten. Beide Themen beschäftigen sich mit modernster **Agentic AI** (KI-Agenten) im Kontext von SAP-Softwareentwicklung.

## 🛠 Gemeinsame technologische Grundlage
Beide Arbeiten basieren auf der gleichen modernen Architektur, haben aber unterschiedliche Schwerpunkte.

* **Architektur:** [Model-Context-Protocol (MCP)](https://modelcontextprotocol.io) – Der Industriestandard zur Verbindung von KI mit Systemen.
* **Komponenten:**
    * **MCP Host:** Die von euch entwickelte KI-Logik (Python/JS) mit einem LLM (z.B. lokal via Ollama).
    * **MCP Server:** Schnittstellen, die SAP-Funktionen als "Tools" bereitstellen.
* **Fokus:** **KISS-Prinzip** (Keep It Simple, Stupid). Es geht nicht um perfekten Code, sondern um das Abbilden eines intelligenten Prozesses.

---

## 💡 Thema 1: Der Interaktive Co-Pilot (DRTOOL)
**Fokus: Korrektur & Mensch-Maschine-Interaktion**

* **Szenario:** Ein Anwender validiert Bundesbank-Meldungen. Aktuell ist Fehlerkorrektur manuelle Handarbeit.
* **Die Idee:** Ein KI-Agent ("Co-Pilot") analysiert das Fehlerprotokoll automatisch, versteht das Problem und macht einen konkreten Änderungsvorschlag.
* **Der Prozess:** `Validate` -> `Analyze` -> **`Suggest`** -> `User-Approval` -> `Fix`.
* **Deine Aufgabe:** Entwicklung des Hosts, der zwischen Fehlerprotokoll und User vermittelt (Human-in-the-Loop).

👉 **[📄 Zum detaillierten Exposé (Thema 1)](./exposeThema1_DrtoolCopilot.md)**

---

## 🤖 Thema 2: Der Autonome Wartungs-Agent (SRT)
**Fokus: Planung & System-Orchestrierung**

* **Szenario:** Schnittstellenänderungen kommen als unstrukturierte PDF/SQL-Texte. Ein Entwickler muss diese manuell über mehrere Systeme (SAP, Excel, Confluence) hinweg einpflegen.
* **Die Idee:** Ein autonomer KI-Agent liest die Spezifikation, erstellt selbstständig einen Plan und führt ihn Schritt für Schritt aus.
* **Der Prozess:** `Analyze Input` -> **`Create Plan`** -> `Execute Tool Chain` (Multi-Server).
* **Deine Aufgabe:** Entwicklung des Hosts, der unstrukturierten Text in einen Plan wandelt und mehrere MCP-Server orchestriert.

👉 **[📄 Zum detaillierten Exposé (Thema 2)](./exposeThema2_SrtWartungAgent.md)**

# Projektstruktur
## Verzeichnis **embeddings** : 🚀 locales RAG & embedding Demos

Enthält Beispiele wie ein *Agentic/RAG workflow* mit Node.js and Ollama implementiert werden könnte. Alles läuft lokal auf dem Rechner benötigen keine vektor datenbanken und frameworks. 

### 🛠 Setup & Prerequisites
Um die Beispiele starten könne versichere dich ob **[Ollama](https://ollama.com/)** installiert ist und du entsprechende Modele bereits lokal gespeichert hast.

1. **vorausgesetzte Komponenten( install dependencies):**
   ```bash
   cd embeddings
   npm install

2. Start der **[Demo Ollama/Embedding](https://docs.ollama.com/capabilities/embeddings#javascript)**
    ```bash
    npm run tutorial

3. Start der **Demo für Retrieval Augmentetd Generation(RAG)**
    ```bash
    npm run rag

#### Funktionsweise des RAG Beispiels ([Mistral RAG](https://docs.mistral.ai/capabilities/embeddings/rag_quickstart),[NVIDIA RAG](https://blogs.nvidia.com/blog/what-is-retrieval-augmented-generation/) )

* Schritt 1:  **Knowledge Base Definition**
                Spezifisches Wissen wird als Text in einem JSON-Objekt definiert.
                *Hinweis: Diese Informationen sind dem LLM initial unbekannt (Private Knowledge).*

* Schritt 2:  **Vektorisierung (Embeddings)**
                Mithilfe der **Ollama Embedding API** wird für jeden Eintrag in der Knowledge Base eine Vektor-Repräsentation generiert und im Objekt gespeichert. [Ollama/Embeddings](https://docs.ollama.com/capabilities/embeddings#javascript) , [Mistral/Embeddings](https://docs.mistral.ai/capabilities/embeddings)

* Schritt 3:  **Verarbeitung der Benutzerfrage**
                Das Skript wandelt die Benutzerfrage ebenfalls über die Embedding API in einen Vektor um.

* Schritt 4:  **Ähnlichkeitsanalyse (Similarity Search)**
                Der Vektor der Frage wird mathematisch (Cosine Similarity) mit den Vektoren der Knowledge Base verglichen. Die Liste wird absteigend nach Relevanz sortiert. [Semantic text search using embeddings](https://cookbook.openai.com/examples/semantic_text_search_using_embeddings), [Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) 

* Schritt 5:  **Kontext-Selektion**
                Die **Top-2-Treffer** (die Einträge mit der höchsten Ähnlichkeit) werden extrahiert. Ab hier endet die Vektor-Verarbeitung; es werden wieder die ursprünglichen Textinhalte verwendet.

* Schritt 6:  **RAG-Generierung**
                Aus der Frage und den zwei gefundenen Kontext-Texten wird ein Prompt erstellt. Dieser wird an die **Ollama Chat API** gesendet, um eine präzise Antwort zu generieren, die als Live-Stream ausgegeben wird. [Ollama/Chat](https://docs.ollama.com/capabilities/streaming#javascript)

## Verzeichnis **toolcaling** : Tool calling via LLM Demos

Beispiele von Multi-turn tool calling (Agent loop). Soll zeigen wie ein Agent ein Problem löst und dabei ihm zur Verfügung stehende TOOLs verwendet. Hierzu muss der Agent die Tools kennen und wissen wie diese verwendet werden können.

1. **vorausgesetzte Komponenten( install dependencies):**
   ```bash
   cd toolcaling
   npm install

2. Start der **[Demo Ollama/Tool calling](https://docs.ollama.com/capabilities/tool-calling#calling-a-single-tool)**
    ```bash
    npm run tutorT 

3. Start der **[Multi-turn tool calling (Agent loop)](https://docs.ollama.com/capabilities/tool-calling#multi-turn-tool-calling-agent-loop)**
    ```bash
    npm run tutorA 

