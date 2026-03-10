# Exposé-Grundlage: Interaktiver KI-Co-Pilot für SAP DRTOOL

**Arbeitstitel (Vorschlag):**
Konzeption und prototypische Implementierung eines interaktiven KI-Co-Piloten zur teilautomatisierten Fehlerkorrektur im SAP-Meldewesen (am Beispiel DRTOOL)

## 1. Motivation und Problemstellung
Die Erstellung von regulatorischen Meldungen für die Bundesbank (mittels DRTOOL) ist ein geschäftskritischer Prozess. Der aktuelle Ablauf ist jedoch stark manuell geprägt:
Ein Anwender muss die Validierungsfunktion manuell starten, das zurückgegebene Fehlerprotokoll interpretieren, die fehlerhaften Daten identifizieren und korrigieren. Dieser "Validate-Fix"-Zyklus wird oft mehrfach durchlaufen.

Dieser Prozess ist zeitaufwendig, bindet hochqualifizierte Ressourcen und ist anfällig für menschliche Fehler bei der Interpretation der komplexen Validierungsergebnisse.

## 2. Zielsetzung der Arbeit
Ziel dieser Arbeit ist die Entwicklung eines KI-gesteuerten "Co-Piloten", der den Anwender aktiv unterstützt und seine Rolle vom "Datenbearbeiter" zum "Validierer" wandelt.

Der Agent soll als intelligenter Assistent fungieren. Er soll **autonom** Validierungsfehler analysieren und dem Anwender **konkrete, plausible Korrekturvorschläge** unterbreiten. Der Anwender prüft diesen Vorschlag und muss ihn lediglich per Knopfdruck bestätigen ("Akzeptieren") oder ablehnen ("Ablehnen").

## 3. Methodisches Vorgehen und Architektur
Die Lösung wird als Prototyp auf Basis der offiziellen **Model-Context-Protocol (MCP)** Architektur entwickelt.

### A. MCP Host (Der "Co-Pilot")
Dies ist die Hauptanwendung (der Agent), die entwickelt wird. Sie beinhaltet das LLM (z.B. via Ollama) und orchestriert den interaktiven Prozess. Der Host verwaltet die Client-Verbindungen zu den MCP Servern.

### B. MCP Server (Der "Tool-Anbieter")
Für diese Arbeit wird ein primärer **"DRTOOL-Server"** entwickelt, der als Brücke zum SAP-System dient. Er stellt dem Host die SAP-Funktionen als standardisierte "Tools" und "Resources" zur Verfügung:
* **Tools:** `Update_Record` (Datenkorrektur), `Generate_Files` (Abschluss).
* **Resources:** `Get_Validation_Protocol` (API-Aufruf, der das Fehlerprotokoll liefert).

### C. Protokoll (Der "Interaktive Loop")
1.  Der **MCP Host** startet und verbindet sich mit dem **`DRTOOL-Server`**.
2.  Der Host ruft die Ressource `Get_Validation_Protocol` ab.
3.  Der Server ruft die DRTOOL-API auf und gibt das Fehlerprotokoll als *Kontext* an den Host zurück.
4.  Der Host sendet diesen *Kontext* an sein internes LLM.
5.  Das LLM analysiert den Fehler (Reasoning) und schlägt die Nutzung des `Update_Record`-Tools vor.
6.  Der Host präsentiert diesen Vorschlag dem menschlichen Anwender (Validierer).
7.  Nach Bestätigung führt der Host das Tool auf dem Server aus.
8.  Der Prozess springt zurück zu Schritt 2 (Validierungsschleife).

## 4. Erwartete Ergebnisse und Abgrenzung
Das Ergebnis ist ein funktionaler Prototyp (MCP Host), der sich mit einem MCP Server verbindet, um den interaktiven "Validate-Analyze-Suggest-Fix"-Loop zu demonstrieren.

* **Im Scope:** Kernlogik des Hosts, Prompt Engineering für Fehleranalyse, Implementierung des MCP Servers für DRTOOL-APIs.
* **Out of Scope:** Entwicklung der DRTOOL RAP APIs selbst (diese existieren bereits), komplexe Benutzeroberfläche (KISS-Prinzip).
