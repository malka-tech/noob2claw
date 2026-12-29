# Noob2Claw – Folge 25: Lokale KI aktiv einsetzen

Ziel: Ein bestehender OpenClaw- oder Hermes-Agent richtet auf einem freigegebenen
AMD Ryzen AI Max+ 395 einen lokalen Modellserver ein. Anschließend verwenden
OpenClaw und Hermes diesen Server für Textaufgaben und erlaubte MCP-Werkzeuge.

Die Konfiguration wird erklärt, die eigentliche Einrichtung kann der Agent
übernehmen. **Die Veröffentlichung dieser Unterlagen installiert nichts.**
Die Zielhardware wurde für diese Dokumentation nicht praktisch getestet.

## Unterlagen in Reihenfolge

1. [0_Startprompt.md](0_Startprompt.md) – vollständiger Auftrag für den Agenten.
2. [1_AMD_und_Modell.md](1_AMD_und_Modell.md) – Bestandsaufnahme, Runtime, Qwen4 und Netzwerk.
3. [2_OpenClaw_und_Hermes.md](2_OpenClaw_und_Hermes.md) – Konfigurationsdateien und kontrollierter Wechsel.
4. [3_Abnahme_und_Rueckweg.md](3_Abnahme_und_Rueckweg.md) – echte Tests, Fehlerdiagnose und Rollback.

## Referenzprofil

- Linux auf dem AMD-Rechner, GPU-Inferenz über einen unterstützten ROCm-Stack.
- Ollama als Modellserver; kein eigenes Training und kein Finetuning.
- **Qwen4**, konkret `qwen4:35b-a3b-q4_K_M` aus dem
  [Ollama-Katalog](https://ollama.com/library/qwen4).
- Planungsprofil: 128 GB RAM; kleinere Ausstattungen nur nach Speicherprüfung.
  Das ist eine gewählte Ausgangsbasis, keine behauptete Mindestanforderung.
- Ein gleichzeitiger Modellauftrag, zunächst 65.536 Kontexttokens für das
  gemeinsame Agentenprofil. Kleine direkte Anfragen zuerst testen.
- Erst Text und ein ungefährlicher lesender MCP-Aufruf; Bildverarbeitung,
  Audio, Parallelagenten und automatisierte Schreibaktionen sind nicht Teil der Abnahme.

Quellenstand: 29.12.2026. Der Katalog nennt für die gewählte Quantisierung etwa
37 GB Downloadgröße; das ist **nicht** der gesamte RAM-Bedarf. Modelltag und
Digest vor Ort protokollieren: Auch ein benannter Tag kann später aktualisiert werden.
Ist das Modell mit der installierten Runtime nicht verfügbar, anhalten und
den konkreten Fehler melden – nicht still ein anderes Modell installieren.

## Vorführbarer Ablauf

Bestand zeigen → Installationsauftrag an den bisherigen Agenten → Plan prüfen →
lokale Antwort am Modellserver → Konfigurations-Diff → einen Agenten umstellen →
Wiki-Abfrage über bestehendes MCP → zweiten Agenten getrennt testen → Rückweg zeigen.

Die [Grundlagenfolge 24](../folge_24_lokale_ki_grundlagen/README.md) ist Voraussetzung.
Folgen 5/6 werden nicht neu installiert, Folge 21 bleibt die getrennte Audiofolge.
Es entstehen weder ein neuer Noob2Claw-Provider-Editor noch zusätzliche Cronjobs.
