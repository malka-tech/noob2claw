# Folge 25 – AMD-Inferenzserver und Qwen4

## 1. Bestandsaufnahme, noch keine Änderungen

Auf dem ausdrücklich ausgewählten AMD-Host:

```bash
cat /etc/os-release
uname -r
lscpu
free -h
df -h
lspci -nnk | grep -A3 -Ei 'VGA|Display|3D'
ls -l /dev/dri /dev/kfd
command -v ollama
```

Fehlende Programme/Geräte sind ein Befund. Keine Ausgabe mit Zugangsdaten ins
öffentliche Repository kopieren. BIOS-Version, RAM-Zuteilung und GPU-Modell
zusätzlich dokumentieren. GPU-Zugriff unter dem späteren Dienstkonto prüfen.

Für Ryzen gilt die [AMD-Ryzen-Kompatibilitätsmatrix](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/compatibility/compatibilityryz/native_linux/native_linux_compatibility.html),
nicht pauschal jede Anleitung für Instinct-Server. Eine zum Quellenstand
dokumentierte Kombination ist Ubuntu 24.04.4 mit ROCm 7.2.1 und gfx1151.
Sie muss außerdem zur gewählten Ollama-Version passen; der PyTorch-Support einer
Matrix ist allein kein Ollama-Funktionstest.

Die [Ollama-Hardwareliste](https://docs.ollama.com/gpu) führt den Ryzen AI Max+ 395
unter Linux. ROCm und GPU-Gerätezugriff müssen vorhanden sein. Keine NVIDIA-
CUDA-Anleitung übernehmen, kein `HSA_OVERRIDE_GFX_VERSION` auf Verdacht setzen.
Vulkan ist eine alternative Backend-Entscheidung mit eigener Prüfung, kein
stiller Austausch während dieser Referenzinstallation.

Treiberinstallation ist distributions- und versionsabhängig. Der Agent muss
die konkrete AMD-Anleitung passend zum Inventar wählen und notwendige Root-
Schritte vorher nennen. Ein Dienstbenutzer benötigt gezielt GPU-Geräterechte;
kein `chmod 777` und kein dauerhaft als root laufender Agent.

## 2. Runtime installieren

Bei vorhandener Ollama-Installation zuerst Version, Dienst und Modelle prüfen.
Nicht erneut installieren oder automatisch aktualisieren. Bei einer frischen,
freigegebenen Linux-Installation den offiziellen Installer zunächst herunterladen
und lesen, anschließend erst ausführen:

```bash
install_dir=$(mktemp -d)
curl -fL https://ollama.com/install.sh -o "$install_dir/install.sh"
less "$install_dir/install.sh"
sh "$install_dir/install.sh"
ollama --version
systemctl status ollama --no-pager
```

Dieser Schritt benötigt gegebenenfalls Administratorrechte und verändert das
System. Quelle: [Ollama unter Linux](https://docs.ollama.com/linux).
Release und Installer-Prüfsumme im privaten Installationsbericht festhalten;
für Wiederholungen dieselbe geprüfte Release verwenden, nicht blind „latest“.
Kein zweites `ollama serve` neben einem bereits laufenden Dienst starten.

Den bestehenden Dienst mit `sudo systemctl edit ollama` ergänzen, nicht ersetzen:

```ini
[Service]
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_NUM_PARALLEL=1"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
Environment="OLLAMA_NO_CLOUD=1"
```

Nach Prüfung des bestehenden Overrides:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
curl --fail --silent --show-error http://127.0.0.1:11434/api/version
```

Die Begrenzungen sind ein Startprofil für diesen Aufbau, keine generelle
Leistungsoptimierung. Laufende Modellanfragen vor einem Neustart beenden lassen.
Der Dienst ist der Autostartmechanismus; kein Cronjob dafür.
`OLLAMA_NO_CLOUD=1` deaktiviert Ollamas eigene Cloudfunktionen; andere Agenten-
Provider werden dadurch nicht gesperrt. Dienstvariablen und GPU-Status erläutert
die [Ollama-Betriebsreferenz](https://docs.ollama.com/faq).

## 3. Konkretes Modell installieren

Der [verifizierte Modelltag](https://ollama.com/library/qwen4:35b-a3b-q4_K_M)
ersetzt die ungenaue Schreibweise „Qen4“. Download erst nach Speicherfreigabe:

```bash
ollama pull qwen4:35b-a3b-q4_K_M
ollama show qwen4:35b-a3b-q4_K_M
curl --fail --silent --show-error http://127.0.0.1:11434/api/tags
```

Den Digest aus `/api/tags`, Quantisierung und Runtime-Version protokollieren.
Nicht den gesamten Arbeitsspeicher für Gewichte einplanen: Betriebssystem,
Runtime, Kontextzustände und Lastspitzen benötigen Reserve.

Für beide Agenten ein eigenes lokales Profil anlegen. Den folgenden Inhalt als
`Modelfile.noob2claw` im Arbeitsverzeichnis speichern:

```text
FROM qwen4:35b-a3b-q4_K_M
PARAMETER num_ctx 65536
PARAMETER num_predict 2048
```

```bash
ollama create noob2claw-qwen4:local -f Modelfile.noob2claw
ollama show noob2claw-qwen4:local --modelfile
```

Das ist ein Profilalias, kein trainiertes neues Modell. Das originale Chattemplate
bleibt erhalten. Parameter und Erstellung sind in der
[Modelfile-Referenz](https://docs.ollama.com/modelfile) dokumentiert.
65.536 Tokens müssen tatsächlich mit ausreichend Reserve laufen; ein beworbenes
Millionen-Kontextfenster wird hier nicht ausgereizt. Wenn das Profil nicht passt,
anhalten und Modell-/Hardwareplanung abstimmen, nicht Kontextmetadaten fälschen.

## 4. Kleine Anfrage, dann GPU-Nachweis

```bash
curl --fail --silent --show-error --max-time 300 \
  http://127.0.0.1:11434/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"model":"noob2claw-qwen4:local","messages":[{"role":"user","content":"Antworte kurz auf Deutsch: Was ist lokale KI?"}],"stream":false,"options":{"num_predict":512}}'
ollama ps
journalctl -u ollama -n 80 --no-pager
```

Antworttext, tatsächlichen Prozessor-/Offload-Status und Serverfehler prüfen.
Eine erfolgreiche Antwort allein beweist keine GPU-Nutzung. Läuft das Modell
nur auf CPU, ist die AMD-GPU-Abnahme nicht bestanden. Logs nur bereinigt teilen.
Wenn Reasoning das Ausgabelimit verbraucht, Sampling-/Reasoning-Profil gemäß
Modellkarte prüfen; eine leere sichtbare Antwort nicht als Erfolg werten.

## 5. Vorhandene Agenten-VMs verbinden

Bei Agent und Modellserver auf derselben Maschine bleibt es bei Port 11434.
Für einen Agenten auf einer anderen Maschine ist ein Loopback-SSH-Tunnel das
Beispiel. Die Platzhalter werden durch freigegebene Verbindungsdaten ersetzt:

```bash
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 \
  -L 127.0.0.1:11435:127.0.0.1:11434 BENUTZER@AMD_HOST
```

Hostschlüssel vorab prüfen; keine Prüfung deaktivieren. Der Befehl läuft im
Vordergrund, ein zweites Terminal führt den Test aus:

```bash
curl --fail --silent --show-error http://127.0.0.1:11435/api/tags
```

Für den Dauerbetrieb muss dieser Tunnel unter dem passenden Konto als
überwachter Dienst mit vorhandener Schlüsselanmeldung eingerichtet und nach
Neustart getestet werden. Ein offenes Terminal ist kein Dauerbetrieb. Bei
Containern muss der Tunnel im erreichbaren Netzwerk-Namensraum liegen.

Alle folgenden Beispiele verwenden Port **11434 bei gleicher Maschine**;
für den gezeigten Tunnel wird er in beiden Agenten durch **11435** ersetzt.
Ollamas lokaler Platzhalter-Key ist keine Zugriffssperre. Eine LAN-Freigabe
benötigt separat authentifizierten, verschlüsselten Zugang und begrenzte Quellen.
