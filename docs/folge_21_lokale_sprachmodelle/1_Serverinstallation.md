# Folge 21 – Einen eigenen Speech-Server aufbauen

## Bestätigter Bestand vom 29.12.2026

Lesende Prüfung des Referenzservers, keine Produktivänderungen:

| Baustein | Beobachteter Bestand |
| --- | --- |
| Host | Ubuntu 26.04.1 LTS, etwa 59 GiB sichtbarer RAM |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16.303 MiB, Treiber 580.173.02 |
| Betrieb | Drei Docker-Container: Gateway, STT, TTS; alle healthy |
| Gateway | Eigene FastAPI-Anwendung; Port 8100; Audio-API unter `/v1` |
| STT | Image `ghcr.io/speaches-ai/speaches:0.8.3-cuda` |
| STT-Modellzuordnung | `whisper-large-v3` → `Systran/faster-whisper-large-v3` |
| TTS | Eigener CosyVoice-Wrapper, Modellpfad `Fun-CosyVoice3-0.5B-2512` |
| TTS-Builddatei | CosyVoice-Commit `074ca6dc9e80a2f424f1f74b48bdd7d3fea531cc` |
| Laufende TTS-Umgebung | PyTorch `2.7.1+cu128`, CUDA-Build `12.8` |
| Statusaufrufe | `/health` und `/ready` antworten erfolgreich |

**Offen:** `torch.cuda.is_available()` meldete im laufenden TTS-Container `False`,
obwohl die Host-GPU sichtbar ist. GPU-Inferenz ist nicht nachgewiesen. Vor dem
Dreh Container-GPU-Zuordnung prüfen und echte Inferenz messen. Dies beweist
nicht, dass TTS insgesamt ausgefallen ist. Health ist kein Modell-/Qualitätstest.

Dies sind Bestandsdaten, keine Hardware-Mindestanforderungen oder Empfehlung,
diese Paketversionen ungeprüft neu zu installieren. Der Commit stammt aus der
Builddatei, nicht aus vollständig geprüfter Build-Provenienz. Modellrevisionen
müssen noch exakt gepinnt werden. Keine neue Audioinferenz wurde durchgeführt.

## Architektur

```text
Mikrofon → Noob2Claw → Speech-Gateway → Speaches/Whisper → bearbeitbarer Text
    → bewusstes Senden → gewähltes Chatmodell → Antworttext
    → Noob2Claw → Speech-Gateway → CosyVoice → Lautsprecher
```

STT erkennt Sprache, TTS spricht Text. Das Chatmodell beantwortet die Frage.
„OpenAI-kompatibel“ bezeichnet das API-Format, nicht den Aufruf von OpenAI.
Nur der Gateway veröffentlicht einen Hostport. Ein Docker-Bridge-Netz allein
verhindert keine ausgehenden Internetverbindungen. Modelldownload und spätere
Inferenz getrennt betrachten; lokale Verarbeitung über Verbindungsdaten prüfen.

## Installationsplan für eine freigegebene Testinstanz

1. Linux-Testserver auswählen, RAM, Speicher, GPU und Treiber erfassen. Der
   NVIDIA-Aufbau dieser Folge ist nicht die AMD-Anleitung aus Folge 25.
2. Docker/Compose und passende GPU-Container-Unterstützung nach den offiziellen
   Anleitungen installieren. GPU im Container nachweisen, nicht nur auf dem Host.
3. Bereinigtes Releasepaket erstellen: Compose, Gateway, TTS-Wrapper, Dockerfiles,
   Abhängigkeiten, Modellrevisionen, Konfigurationsbeispiel und Tests. Die lokalen
   Referenzimages sind keine öffentlich herunterladbaren Images.
4. Code, Modellcache, Stimmen und temporäre Audios trennen. Minimale Dienstrechte,
   Secrets außerhalb Git und restriktive Dateirechte vorsehen.
5. Modelle bewusst vorladen und Revisionen festhalten. Compose überschreibt im
   Referenzsystem den Docker-Entrypoint durch einen eigenen Wrapper. Deshalb
   nicht voraussetzen, dass fehlende Modelle automatisch heruntergeladen werden.
6. Eigene oder ausdrücklich freigegebene Demostimme plus passendes Transkript
   bereitstellen. Keine privaten Referenzstimmen kopieren. Modelllizenz und
   Rechte an einer Stimme sind getrennte Voraussetzungen.
7. Gateway mit Bearer-Authentifizierung, Upload-/Textlimits, Queue und Timeouts
   konfigurieren. Mit je einer STT-/TTS-Anfrage gleichzeitig beginnen; höhere
   Parallelität erst nach Messung freigeben.
8. Nur vom Noob2Claw-Backend über HTTPS mit gültigem Zertifikat oder geschützten
   Tunnel zugänglich machen. Token nie an den Browser und Backends nicht direkt
   veröffentlichen. Netzwerk- und Zertifikatsprüfung nicht abschalten.
9. Health, echte STT-/TTS-Anfragen und dann Noob2Claw testen. Neustart, Cache,
   Dateilöschung und Rückweg prüfen. Vorher alte Audiozuweisungen sichern.

## Verbindlicher Lieferumfang des Installationsagenten

Der Agent muss die folgenden Artefakte auf dem ausgewählten Ziel erstellen und
testen. Dies ist ein Soll-Verzeichnis, keine Behauptung, dass diese Dateien schon
im Zuschauer-Repository liegen. Installationswurzel konfigurierbar machen;
beispielsweise `/opt/noob2claw-speech`, ohne bestehende Installationen zu überschreiben.

```text
noob2claw-speech/
  compose.yaml
  gateway/Dockerfile
  gateway/requirements.lock
  gateway/app.py
  tts/Dockerfile
  tts/requirements.lock
  tts/server.py
  config/speech.env.example
  config/speech.env             # nur auf dem Ziel, nicht in Git
  models/                      # persistenter Modellcache
  voices/                      # nur freigegebene Stimmen
  scripts/install.sh
  scripts/test.sh
  scripts/rollback.sh
  INSTALLATION.md
  VERSIONS.md
  ABNAHME.md
```

### Abhängigkeiten und Startreihenfolge

- Host: Linux, Docker Engine, Compose-Plugin; bei NVIDIA eine kompatible
  Container-GPU-Anbindung. Keine festen Paketbefehle für unbekannte Distributionen.
  Der Agent ermittelt Distribution/Architektur und verwendet die dazugehörigen
  offiziellen Installationswege. CPU-Betrieb nur nach ausdrücklicher Entscheidung.
- STT: Speaches mit faster-whisper und dem Modell
  `Systran/faster-whisper-large-v3`. Verifiziertes Image samt Digest dokumentieren.
- TTS: CosyVoice-Laufzeit mit `FunAudioLLM/Fun-CosyVoice3-0.5B-2512`, kompatiblem
  PyTorch/CUDA sowie FFmpeg und den notwendigen Audiobibliotheken. Eigenen
  Wrapper mit definiertem Eingabe-/Ausgabevertrag erstellen. Die Referenzversionen
  oben sind Ausgangsdaten, keine Garantie für andere GPUs oder neue Paketstände.
- Gateway: FastAPI/ASGI oder gleichwertige geprüfte HTTP-Laufzeit, HTTP-Client,
  Multipart-Unterstützung und FFmpeg für die Audioausgabe. Abhängigkeiten pinnen.
- Erst Laufzeiten und GPU-Test, dann Modelldownload, dann lokale Modellinferenz,
  dann Backends, dann Gateway, zuletzt die Noob2Claw-Anbindung starten.

Alle Modellrevisionen und Image-Digests in `VERSIONS.md` festhalten. Prüfsummen
des eigenen Gateway-/Wrappercodes dokumentieren. Unbekannte oder nicht mehr
verfügbare Versionen nicht still ersetzen; Anpassung im Plan begründen.

### Vertrag zwischen Gateway und Backends

Speaches übernimmt intern Multipart-Transkription. Der Gateway übersetzt die
öffentliche Modellkennung in den Backend-Modellnamen. Nur unterstützte Modelle
zulassen. Eine leere Transkription darf nicht automatisch an ein Chatmodell gehen.

Der TTS-Wrapper lädt das Modell einmal pro Prozess und hält es für Folgeanfragen
bereit. Er nimmt Text und eine validierte Stimmkennung entgegen, wählt intern
die freigegebene Referenz-WAV samt Transkript und ruft die zur gepinnten Version
gehörige CosyVoice-Inferenz auf. Kein beliebiger Dateipfad oder Download aus
Benutzereingaben. Er liefert PCM oder WAV mit dokumentierter Samplerate;
Gateway konvertiert bei Bedarf in MP3. Tatsächliche Samplerate prüfen, nicht
eine Konstante eines anderen Modells übernehmen.

Beide Backends nur im internen Container-Netz erreichbar machen. Der Gateway
validiert Requests vor der Weitergabe, vereinheitlicht Fehler und begrenzt
Warteschlange und Arbeitsspeicher. Eigene Implementierung anhand des Vertrags
testen, nicht ungeprüft Produktionscode kopieren.

### Beispielkonfiguration als zu implementierender Vertrag

Diese Schlüssel sind Vorgaben für das neu zu erstellende Gateway/Compose-Paket,
keine garantierten Umgebungsvariablen unveränderter Upstream-Programme:

```dotenv
SPEECH_BIND_ADDRESS=127.0.0.1
SPEECH_PORT=8100
STT_MODEL_ID=whisper-large-v3
STT_BACKEND_MODEL=Systran/faster-whisper-large-v3
TTS_MODEL_ID=cosyvoice-3
TTS_MODEL_REPO=FunAudioLLM/Fun-CosyVoice3-0.5B-2512
MAX_UPLOAD_MB=20
MAX_AUDIO_SECONDS=120
MAX_TTS_CHARS=2000
STT_MAX_CONCURRENCY=1
TTS_MAX_CONCURRENCY=1
QUEUE_TIMEOUT_SECONDS=30
REQUEST_TIMEOUT_SECONDS=120
```

Ein starkes zufälliges `SPEECH_API_TOKEN` auf dem Ziel erzeugen und nur über eine
geschützte Secret-Datei einlesen; kein realer Token im Beispiel. Modellrevisionen
und Demostimme ergänzt der Agent nach Quellen-/Rechteprüfung. Parameter müssen
tatsächlich durchgesetzt werden: Uploadgröße vor vollständigem Einlesen begrenzen,
Audio prüfen, Warteschlange deckeln und hängende Jobs abbrechen. Beispielwerte
sind konservative Startwerte, keine gemessenen Leistungsgrenzen.

Loopback passt bei lokalem Reverse Proxy. Bei getrenntem Webserver stellt der
Agent einen genehmigten TLS-Proxy oder Tunnel bereit und testet den Aufruf aus
dem tatsächlichen Backend-Kontext. Nicht einfach `0.0.0.0` ungeschützt veröffentlichen.

### Anforderungen an die Skripte

`install.sh` muss wiederholbar sein: Voraussetzungen prüfen, bestehende Daten
erhalten, Secrets nicht überschreiben, fehlende Modelle revisionsgebunden laden,
Images bauen und Dienste starten. Keine pauschalen Upgrades oder fremden Dienste
stoppen. Bereits vorhandene Ports/Installationen als Konflikt melden.

`test.sh` prüft den API-Vertrag mit freigegebenen Audios, Statuscodes, abspielbarer
Ausgabe und tatsächlicher Modellverarbeitung. Secrets niemals per Shell-Trace
oder in Ausgaben offenlegen. `rollback.sh` stellt nur die gesicherten Änderungen
dieser Installation wieder her; Modellcache und Nutzerdateien nicht löschen.

Erst wenn das Paket vollständig vorliegt, dessen konkrete Installationsbefehle
in `INSTALLATION.md` eintragen und auf dem freigegebenen Ziel ausführen.
Ein frischer Testaufbau wurde für diese Dokumentationsveröffentlichung nicht
durchgeführt; ihn schuldet der ausführende Agent als Teil der Abnahme.

## Übertragung auf Noob2Claw

- Ein Anbieter, zwei Fähigkeiten; keine neue Chatoberfläche. Folge 17/18 nutzen.
- Kurz-/Leisesprache, Stille und Rauschen testen. Der Referenzcode besitzt einen
  deutschen VAD-Fallback; das ist keine universelle Mehrsprachenlösung.
- Referenz-Logs können in Sonderfällen Transkriptfragmente enthalten. Für die
  Zuschauerfassung nur technische Metadaten protokollieren.
- Zunächst vollständige MP3-Antworten; PCM-Streaming benötigt eigenen Player und
  bleibt optional. Keine Behauptung eines vollständigen Realtime-Voice-Chats.
- Dauerbetrieb durch Container/Dienst, nicht durch minütlichen Cronstart.
  Anwendungsseitiges Aufräumen nutzt den Mastercron aus Folge 20.
- Updates zuerst in der Testinstanz, mit gesicherter Konfiguration und Rückweg.

## Primärquellen

- [CosyVoice](https://github.com/QwenAudio/CosyVoice)
- [Fun-CosyVoice3-0.5B-2512](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512)
- [Speaches](https://github.com/speaches-ai/speaches)

Diese Quellen ersetzen weder den Gateway noch die Abnahme der Noob2Claw-Anbindung.
