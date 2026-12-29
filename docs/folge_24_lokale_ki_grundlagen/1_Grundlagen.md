# Folge 24 – Was passiert bei lokaler KI?

## 1. Drei unterschiedliche Bausteine

| Baustein | Aufgabe | Beispiel |
| --- | --- | --- |
| Modell | Gelernte Gewichte und Architektur; berechnet mögliche nächste Tokens | Qwen4 |
| Inferenz-Runtime | Lädt das Modell, rechnet auf CPU/GPU, verwaltet Speicher und stellt eine API bereit | Ollama, llama.cpp, vLLM |
| Agentenlaufzeit | Baut den Kontext, ruft das Modell auf, prüft und führt erlaubte Werkzeuge aus | OpenClaw, Hermes |

Ein Modell ist weder eine Datenbank mit fertigen Antworten noch automatisch ein
Agent. Es besitzt ohne angebundene Werkzeuge keinen Zugang zum Wiki, Terminal
oder ERP. Die Agentenlaufzeit verarbeitet Werkzeugvorschläge und entscheidet
innerhalb ihrer Berechtigungen, ob sie diese ausführt.

„Runtime“ kann auch Node.js oder Python meinen. Hier bezeichnet
**Inferenz-Runtime** ausdrücklich den Dienst, der Modellgewichte ausführt.
Ollama installiert nicht automatisch OpenClaw, und OpenClaw ersetzt keinen GPU-Treiber.

## 2. Training und Inferenz

Beim Training werden Gewichte gelernt. Bei der Inferenz nutzt man diese Gewichte
für neue Eingaben. Ein Modelldownload und ein Gespräch trainieren das Modell
nicht automatisch weiter. Dateien, Erinnerungen und ein Wiki vergrößern den
verfügbaren Kontext, ändern aber nicht von selbst die Modellgewichte.

Offene Gewichte bedeuten nicht automatisch beliebige Nutzungsrechte. Lizenz,
Herkunft, Modellvariante und unterstützte Runtime werden vor dem Download geprüft.

## 3. Tokens und Kontext

Ein Token ist eine Verarbeitungseinheit des Tokenizers: etwa ein Wortteil,
Satzzeichen oder eine andere kodierte Einheit. Es gibt keinen universellen
Umrechnungsfaktor „ein Wort = ein Token“. Sprache, Code und Modell beeinflussen
die Anzahl; Bilder werden je nach Architektur anders verarbeitet.

Zum Kontext gehören nicht nur die letzte Frage, sondern auch Systemanweisungen,
Verlauf, Werkzeugbeschreibungen, geladene Dokumente und Werkzeugergebnisse.
Ausgabe benötigt ebenfalls Platz. Ein großes beworbenes Kontextfenster ist keine
Zusage, dass der eigene Rechner es schnell und mit ausreichendem Speicher ausführt.
Kontextkürzung oder Zusammenfassung kann Informationen verlieren.

## 4. Der Weg einer Anfrage

```text
Benutzer → OpenClaw/Hermes baut Kontext → lokale Modell-API
         → Tokenisierung → Prefill → Decode/Streaming → Agent → Benutzer
                                                       ↓
                            erlaubtes Werkzeug → Ergebnis → nächste Modellrunde
```

**Prefill:** Die Runtime verarbeitet den Eingabekontext und erzeugt interne
Zustände für die anschließende Generierung. Je nach Architektur können Teile
parallel berechnet und passende frühere Zustände wiederverwendet werden.

**Decode / Token Generation:** Die Antwort entsteht schrittweise. Das Modell
berechnet Verteilungen möglicher Folgetokens; die gewählte Sampling-Methode
bestimmt die Auswahl. Höhere Temperatur bedeutet nicht automatisch bessere Qualität.

**KV-Cache:** Viele Transformer speichern bereits berechnete Schlüssel/Werte,
damit nicht jede Ausgabe die gesamte Vergangenheit neu berechnen muss. Hybride
Architekturen können weitere oder andere Zustände verwenden. Speicherbedarf
hängt von Architektur, Kontext und parallelen Anfragen ab, nicht nur von Gewichten.

## 5. Geschwindigkeit richtig lesen

- Prefill-Durchsatz: verarbeitete Eingabetokens pro Sekunde.
- Decode-Durchsatz: erzeugte Tokens pro Sekunde während der Ausgabe.
- TTFT: Zeit vom definierten Anfragebeginn bis zum ersten erzeugten Token.
- Zeit bis zum ersten **sichtbaren Antworttext** kann bei Reasoning-Modellen
  deutlich länger sein. Ein interner Denk-Token ist noch keine sichtbare Antwort.
- Gesamtdauer enthält auch Laden, Warteschlange, Netzwerk und Werkzeugrunden.

Rechenbeispiel, **keine Messung**: 8.000 Eingabetokens bei 2.000 Tokens/s ergeben
etwa vier Sekunden reine Eingabeverarbeitung. Weitere 200 Ausgabetokens bei
20 Tokens/s benötigen ungefähr zehn Sekunden. TTFT ist nicht einfach der
Kehrwert des Prefill-Durchsatzes: zusätzliche Zeiten und Caches verändern das Ergebnis.

Vergleiche nur bei gleichem Modell, Quantisierung, Eingabetext, Ausgabeumfang,
Kontext, Parallelität und Cachezustand. Kalten Modellstart getrennt von warmem
Betrieb ausweisen. Keine Benchmarkwerte aus anderen Rechnern übernehmen.

## 6. Modellgröße, MoE und Quantisierung

Parameter sind gelernte Zahlen. Mehr Parameter können mehr Fähigkeiten bieten,
garantieren aber keine bessere Antwort auf jede Aufgabe. Ein MoE-Modell aktiviert
nur einen Teil seiner Experten pro Token. Trotzdem müssen die übrigen Gewichte
gespeichert und bei Bedarf erreichbar sein: „3B aktiv“ heißt nicht „Speicher wie 3B“.

Quantisierung reduziert die Genauigkeit der gespeicherten Zahlen und meist den
Speicherbedarf. Qualität und Geschwindigkeit hängen von Verfahren und Hardware ab.
Q4_K_M bezeichnet eine konkrete Quantisierung, kein neues Training und keine
Garantie auf GPU-Unterstützung. Eine GGUF-Datei ist ein Modellformat, keine Runtime.

Für die Folgesendung wird Qwen4 verwendet. Die offizielle Modellfamilie und deren
Architektur sind beim [Qwen-Projekt](https://github.com/QwenLM/Qwen4) beschrieben.
Die konkrete, überprüfte Variante steht in Folge 25; nicht aus dem Namen eine
Speicherrechnung oder unterstützte Modalität ableiten.

## 7. AMD-Rechner und Speicher

Der vorgesehene Ryzen AI Max+ 395 besitzt CPU, integrierte GPU und NPU.
Das sind unterschiedliche Rechenwege. Eine NPU-TOPS-Angabe sagt nicht, wie schnell
das gewählte Modell unter Ollama läuft. Unsere Anleitung nutzt die GPU-Inferenz,
nicht automatisch die NPU. AMD beschreibt den 395 mit Radeon 8060S und gemeinsamem
Speicher in seinen [Plattformhinweisen](https://www.amd.com/en/blogs/2025/amd-ryzen-ai-max-upgraded-run-up-to-128-billion-parameter-llms-lm-studio.html).

Gemeinsamer RAM ist kein unbegrenzter VRAM: Betriebssystem, GPU, Modellzustände
und andere Programme teilen Ressourcen. BIOS-Einstellungen und Treiber können
die nutzbaren Bereiche begrenzen. Ein Modell, das gerade noch hineinpasst, kann
bei längerem Kontext oder zwei Agenten gleichzeitig scheitern. Swap ist keine
gleichwertige Erweiterung schnellen Inferenzspeichers.

## 8. Lokal bedeutet nicht automatisch offline

Die Modellrechnung kann lokal bleiben, während Websuche, MCP, Audio, Embeddings,
Zusammenfassungen oder ein konfigurierter Ersatzanbieter externe Dienste nutzen.
Für echte lokale Verarbeitung muss jeder dieser Wege geprüft werden.
Downloads und Updates brauchen ebenfalls eine Quelle.

Es entfallen möglicherweise externe Tokengebühren, nicht aber Strom, Hardware,
Wartung oder Wartezeit. Modellqualität, Werkzeugzuverlässigkeit und Antworttempo
werden an den eigenen Aufgaben bewertet. Lokale Modelle erhalten nicht mehr
Rechte, nur weil sie auf dem eigenen Rechner laufen.
