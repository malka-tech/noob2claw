# Folge 25 – Auftrag für OpenClaw oder Hermes

Diesen Auftrag dem **noch funktionierenden** Agenten geben. Vorher Zielhost,
Zugang, erlaubte Änderungen und Wartungsfenster ergänzen. Unausgefüllte Angaben
sind keine Freigabe. Der Agent soll erst prüfen und planen, danach innerhalb
der ausdrücklich genehmigten Grenzen ausführen.

```text
Richte lokale Text-KI für mein bestehendes Noob2Claw-Agentensystem ein.
Lies zuerst die Dokumentation der Folgen 24 und 25 vollständig.

Zielhost/Verbindung: <ausfüllen; keine Passwörter in den Prompt>
Hardware und RAM: <Ryzen AI Max+ 395; tatsächlicher RAM>
Agenten und ihre Hosts/Profile: <OpenClaw, Hermes oder beide konkret angeben>
Erlaubte Paket-/Dienständerungen: <ausfüllen>
Neustart-/Wartungsfenster: <ausfüllen>
Cloud-Nutzung während der Einrichtung: <erlaubt oder nicht erlaubt>
Cloud-Nutzung nach der Umstellung: <standardmäßig keine>

1. Inventarisiere nur lesend OS, Kernel, AMD-GPU, Speicher, Laufwerke, vorhandene
   Runtime, Dienste sowie tatsächliche Agentenprofile und Versionen.
   Prüfe die aktuellen offiziellen Quellen. Zeige einen Plan mit Downloadgröße,
   Speicherbudget, Treiberkompatibilität, geänderten Dateien und Rückweg.
   Fehlen Rechte, RAM oder passende Treiberunterstützung: stoppen und benennen.

2. Sichere nur die betroffenen Konfigurationen geschützt mit Zeitstempel und
   vermerke Besitzer/Rechte. Keine Secrets ausgeben, hochladen oder in Git speichern.
   Bewahre Identitäten, Channels, MCP-Zugänge, Erinnerungen und laufende Aufträge.

3. Installiere nach Planfreigabe Ollama und die benötigten, kompatiblen AMD-
   Komponenten auf dem angegebenen Host. Kein ungefragtes OS-/Kernel-/BIOS-Upgrade.
   Verwende Qwen4 qwen4:35b-a3b-q4_K_M. Prüfe Quelle, Lizenz, Runtime-Unterstützung,
   Modell-Digest und tatsächliche GPU-Nutzung. Kein stiller Ersatzanbieter.
   Nutze das Modellprofil aus Folge 25; beginne mit einer einzelnen Anfrage.

4. Binde den Server an Loopback. Für getrennte Hosts nutze einen genehmigten,
   überwachten SSH-Tunnel oder eine explizit abgesicherte Verbindung.
   Keine öffentliche ungeschützte Modell-API und keine Firewall pauschal öffnen.

5. Teste direkte Modellantworten, Streaming und den effektiven Kontext.
   Ergänze zuerst einen lokalen Provider, ohne das bisherige Standardmodell
   zu entfernen. Zeige den bereinigten Diff. Konfiguriere OpenClaw nativ mit
   Ollama und Hermes über den Custom-Endpunkt. Prüfe das jeweilige Versionsschema.

6. Prüfe Nebenmodelle, Embeddings, Zusammenfassung, Delegation, Audio und Fallbacks.
   Kein Cloud-Fallback ohne ausdrückliche Freigabe. Nicht lokale Funktionen
   deaktivieren oder als weiterhin extern kennzeichnen; keine Offline-Zusage erfinden.

7. Schalte erst nach erfolgreichem Modell- und Werkzeugtest einen Agenten um.
   Plane den eigenen Neustart so, dass eine unabhängige SSH-Sitzung und ein
   Rückweg bestehen. Starte keine Endlosschleife zur Selbstreparatur.
   Prüfe anschließend den zweiten Agenten separat, sofern beauftragt.

8. Führe die Abnahme aus Folge 25 durch. Verwende für MCP einen freigegebenen
   lesenden Wiki-Aufruf mit überprüfbarem Inhalt. Keine Geschäftsaktionen als Test.
   Bei Fehlern den letzten funktionierenden Stand wiederherstellen und prüfen.

Liefere einen bereinigten Bericht: Versionen, Modell/Digest, Hardware, effektiver
Kontext, geänderte Dateien, Dienste, Tests, echte Messwerte, offene Grenzen und
genauer Rückweg. Unterscheide vorbereitet, installiert, gestartet und getestet.
Keine Anwendungsfeatures nebenbei implementieren und nichts auf GitHub laden.
```

Selbstkonfiguration bedeutet nicht, dass der Agent sich Rechte geben oder sein
eigenes Wiederanlaufen garantieren kann. Eine unabhängige Bedienmöglichkeit bleibt
erforderlich. Die vorhandene Runtime muss den Auftrag noch ausführen können,
während der neue lokale Modellpfad eingerichtet wird.
