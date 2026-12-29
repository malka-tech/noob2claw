# Noob2Claw – Folge 21: Eigener lokaler Speech-Server – Sprache erkennen und erzeugen

Ziel: Audio auf einem eigenen Server transkribieren und Sprachausgabe erzeugen,
statt dafür Grok oder OpenAI aufzurufen. Das bestehende Textmodell bleibt davon
unabhängig. Lokales Audio bedeutet nicht automatisch vollständig lokalen Chat.

**Zielplattform: AMD Ryzen AI Max / Max+.** Genaue SKU, GPU, RAM und Linux-Version
ermittelt der Installationsagent. Zielprofil: Whisper large-v3 über
whisper.cpp/Vulkan für STT und CosyVoice 3 über PyTorch/ROCm für TTS.
Die vollständige Audiopipeline muss auf dem Zielhost getestet werden; ein
AMD-Prozessor allein garantiert keine Modellkompatibilität.

Lokale **Text-KI** behandeln die späteren
[Grundlagen in Folge 24](../folge_24_lokale_ki_grundlagen/README.md) und die
[Einrichtung in Folge 25](../folge_25_lokale_ki_einsetzen/README.md).
Die Audioinstallation dieser Folge wird dadurch nicht ersetzt oder als geprüft erklärt.

Status: Agentengestützte Installations- und Integrationsanleitung, überarbeitet
am 29.12.2026 nach lesender Prüfung des Referenzservers.
Container, Konfigurationsdateien und Health/Ready-Antworten wurden geprüft.
Eine Neuinstallation und ein neuer STT-/TTS-Inferenztest sind noch offen.
Dies ist keine bereits implementierte oder abgenommene Noob2Claw-Funktion.

## Arbeitsunterlagen

- [0_Startprompt.md](0_Startprompt.md): Umsetzungsauftrag und Grenzen.
- [1_Serverinstallation.md](1_Serverinstallation.md): Installationsablauf und
  noch offene Nachweise vor einer reproduzierbaren Installation.
- [2_Integration.md](2_Integration.md): Adaptervertrag und Bedienung.
- [3_Abnahme.md](3_Abnahme.md): Umstellung, Tests und Rückweg.

## So verwendest du die Folge

1. Trage im Startprompt deinen **Speech-Zielserver** und deinen
   **Noob2Claw-Webserver samt Projektpfad** ein. Beide dürfen derselbe Host sein.
2. Stelle dem Agenten die notwendigen freigegebenen Zugänge bereit. Keine
   Zugangsdaten in den Prompt oder ins öffentliche Repository schreiben.
3. Lass den Agenten zuerst Bestand und Installationsplan prüfen und gib den
   konkreten Änderungsumfang frei. Danach soll er installieren und implementieren,
   nicht bei einem Konzept stehen bleiben.
4. Er nimmt den Speech-Server in Betrieb, richtet den Audioanbieter in deiner
   Noob2Claw-Instanz ein und testet die gesamte Kette bis zum Browser.

Benötigt werden eine bestehende Noob2Claw-Instanz mit Sprachchat, ein Agent mit
passenden Serverrechten, geeignete Hardware und eine erlaubte Teststimme.
Die Dateien beschreiben den vollständigen Auftrag; sie sind kein vorgebautes
Installationsprogramm. Die konkreten Installationsartefakte erzeugt und prüft der
Agent passend zum angegebenen Zielsystem.

## Verbindliche Abgrenzung

Diese Folge verwendet den geprüften **Speechserver-API-Vertrag**, aber eine
auf AMD angepasste Laufzeit: whisper.cpp/Vulkan für STT und CosyVoice 3 mit
PyTorch/ROCm als zu validierendes TTS-Ziel hinter einem gemeinsamen Gateway.
Der besichtigte NVIDIA-Server ist nur API-/Architekturreferenz, kein AMD-Nachweis.
API-Modellkennungen: `whisper-large-v3` und `cosyvoice-3`.
Der ältere Videoserver-Vertrag (`whisper`/`speech`) ist nicht das Ziel dieser Folge.
Die gleichartigen HTTP-Pfade machen beide Profile nicht austauschbar.

Der Ordnername bleibt zur Link-Kompatibilität bestehen. „Sprachmodelle“ im alten
Pfad ist kein zusätzlicher Folgeninhalt. Folge 20 liefert das Kanban-Board;
Folge 21 liefert die Audioein- und -ausgabe; Folge 24/25 behandeln Text-KI.

## Das Ergebnis für Zuschauer

Eine kurze Aufnahme im Noob2Claw-Chat wird auf dem eigenen Server transkribiert.
Der Text bleibt vor dem Senden bearbeitbar. Die Antwort des unabhängig gewählten
Chatmodells lässt sich über den eigenen Speech-Server vorlesen. Die vorhandene
Sprachoberfläche aus Folge 17 und Jarvis aus Folge 18 werden wiederverwendet.
Keine neue Chatoberfläche, kein neuer System-Cron und kein Wechsel des Textmodells.

Die Webseitenfolge wurde nach [Folge 22](../folge_22_webseite/README.md) verschoben.
Keine internen Adressen, Tokens, privaten Stimmen oder Produktionskonfigurationen
in Git aufnehmen. Nur Zuschauerunterlagen, kein internes Präsentationskonzept.
