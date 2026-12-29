# Folge 21 – Agentenauftrag: Speech-Server installieren und Noob2Claw anbinden

Diesen Auftrag in OpenClaw oder Hermes einfügen. Vorher die Felder ausfüllen.
Zugänge über die freigegebene Verbindungsverwaltung bereitstellen, nicht als
Passwort im Prompt. Der Speech-Host und der Noob2Claw-Webserver können verschieden
sein. Ein Hostname allein erteilt dem Agenten keine Zugriffsrechte.

```text
Installiere einen eigenen lokalen Speech-Server für meine Noob2Claw-Anwendung
und richte die Anwendung vollständig für lokale Transkription und Sprachausgabe ein.
Nicht nur einen Plan schreiben: Nach Freigabe des konkreten Plans implementieren,
installieren, konfigurieren und die gesamte Kette testen.

Speech-Zielserver / freigegebene Verbindung: <ausfüllen>
Betriebssystem, GPU, RAM, freier Speicher: <AMD Ryzen AI Max/Max+; genaue SKU,
Linux-Version, integrierte GPU und tatsächlich verfügbare Ressourcen ermitteln>
Noob2Claw-Webserver / freigegebene Verbindung: <ausfüllen>
Noob2Claw-Projektpfad und Test-/Produktivinstanz: <ausfüllen>
Gewünschte Speech-API-Adresse vom Webserver aus: <ausfüllen oder planen lassen>
Erlaubte Paket-, Container- und Proxyänderungen: <ausfüllen>
Erlaubtes Wartungs-/Neustartfenster: <ausfüllen>
Modelldownloads aus offiziellen Quellen erlaubt: <ja/nein>
Freigegebene Demostimme plus Transkript: <Dateien oder erlaubte Quelle>
Umfang der Audio-Umstellung: <global und/oder ausdrücklich genannte Agents>
Produktivfreigabe nach bestandener Testabnahme: <ja/nein>

1. Lies README und Dokumente 1 bis 3 dieser Folge, die Projektregeln sowie die
   vorhandenen Integrations-, Sprachchat- und Jarvis-Unterlagen (Folgen 14–18).
   Beachte Rechte/Sicherheit und Mastercron aus Folge 19/20. Prüfe den tatsächlichen
   Anwendungscheckout; diese Dokumentation ist keine fertige PHP-Anwendung.

2. Verbinde dich ausschließlich über freigegebene Zugänge mit den beiden Zielen.
   Bestätige Hostidentitäten, Betriebssysteme, Architektur, GPU/Treiber, Speicher,
   bestehende Dienste/Ports und Schreibrechte. Lies den aktuellen Anwendungsstand.
   Stelle fehlende Pflichtangaben gezielt zurück. Keine Hostprüfung abschalten.

3. Lege einen konkreten Plan vor: Zielpfade, Versionen, Modelldownloads/Speicher,
   GPU-Unterstützung, Dienste, API-Adresse, TLS, Firewall, Anwendungsänderungen,
   Testfälle und Rückweg. Ziel ist AMD Ryzen AI Max: STT mit whisper.cpp/Vulkan,
   TTS mit CosyVoice3/PyTorch-ROCm nach Kompatibilitätsprüfung. Die alte NVIDIA-
   Referenz ist keine Installationsvorlage. Nicht still auf CPU/Cloud ausweichen.
   Prüfe GPU/gfx-ID, Linux/Kernel und passende ROCm-/PyTorch-Versionen. Plane
   gemeinsamen RAM für beide Modelle; die NPU ist nicht Teil dieses Aufbaus.
   Kein ungefragtes
   OS-, Kernel- oder Treiberupgrade. Warte auf die Planfreigabe.

4. Sichere nach Freigabe betroffene Konfigurationen und vor DB-Migrationen die
   betroffenen Daten geschützt. Erhalte fremde Änderungen. Erstelle auf dem
   freigegebenen Ziel ein vollständiges Installationspaket gemäß Dokument 1:
   Compose, Dockerfiles, Speech-Gateway, CosyVoice-Wrapper, Beispielkonfiguration,
   gepinnte Abhängigkeiten/Modelle, Installations- und Testskripte sowie Rückweg.
   Nutze verifizierte öffentliche Quellen und baue eigene Images lokal. Keine
   privaten godcore-speech-Images oder Produktionsdateien voraussetzen.

5. Installiere die kompatible Container-/GPU-Laufzeit im genehmigten Umfang.
   Baue whisper.cpp mit Vulkan-Unterstützung aus einem gepinnten Quellstand;
   lade das passende Whisper-large-v3-Modell mit dokumentierter Prüfsumme.
   Lade Fun-CosyVoice3-0.5B-2512 mit festgehaltener Revision und richte eine passende
   PyTorch-ROCm-Umgebung ein. Keine CUDA-Images, NVIDIA-Treiber oder TensorRT als
   Standard installieren. Teste auch sämtliche CosyVoice-Nebenkomponenten auf AMD.
   Richte die erlaubte Stimme ein. Starte STT, TTS und Gateway mit Autostart.
   Prüfe GPU-Zugriff im jeweiligen Modellcontainer und bei echter Inferenz.
   Ein laufender Container oder /health allein reicht nicht.

6. Stelle die API aus Dokument 2 bereit: /health, /ready, /v1/models, /v1/voices,
   /v1/audio/transcriptions und /v1/audio/speech. Modellnamen whisper-large-v3
   und cosyvoice-3. Schütze die API, begrenze Uploads, Laufzeit und Parallelität.
   Keine öffentliche ungeschützte API; interne Backends nicht veröffentlichen.
   Erzeuge den Token sicher auf dem Ziel; zeige ihn nicht im Bericht oder Log.

7. Teste zunächst direkt auf dem Speech-Host, dann vom Noob2Claw-Backend aus.
   Verwende ausschließlich freigegebene Testaudios. Prüfe Transkript, MP3/WAV,
   Fehlermeldungen, Stille und Berechtigungen. Keine Geschäftsaktionen als Test.

8. Implementiere oder ergänze in Noob2Claw den Anbieter lokaler_audio_server
   mit speech_to_text und text_to_speech in der bestehenden Integrationsarchitektur.
   Neue PHP-Fachlogik prozedural, vorhandene Bibliotheken unverändert nutzen.
   Erstelle bei Bedarf rückwärtskompatible Migrationen. Keine zweite Provider-
   oder Benutzerverwaltung. Konfiguriere URL, geheimen Token, Modelle und Stimme
   serverseitig über vorhandene Dienste. Biete Verbindungstest, STT- und TTS-Test
   im Backend an. Keine Tokens im Browser, keine fest eingebauten Zieladressen.

9. Schalte erst nach erfolgreicher Abnahme die genehmigten Audiozuweisungen um.
   Prüfe globale Einstellungen und explizite Agenten-Overrides. Erhalte Textmodell,
   Chatverlauf, Identitäten, MCP und andere Integrationen. Prüfe Sprachchat/Jarvis
   bis zur Wiedergabe im Browser. Transkript vor dem Senden bearbeitbar lassen.
   Kein automatischer Cloud-Fallback und kein neuer System-Cronjob für Inferenz.

10. Prüfe Neustart, Aufräumen, Ausfall und Rückweg gemäß Dokument 3. Bei gescheiterter
    Umstellung vorherige Audiozuweisungen wiederherstellen und prüfen. Lösche keine
    vorhandenen Modellcaches oder Nutzerdaten. Liefere den bereinigten Prüfbericht
    mit getrennten Zuständen: erstellt, installiert, gestartet, integriert, getestet.

Nichts auf GitHub veröffentlichen. Keine privaten Referenzstimmen übernehmen.
Keine unaufgeforderten Änderungen an anderen Servern. Bei fehlender Berechtigung
stoppen und den konkreten fehlenden Zugriff nennen, keine Umgehung versuchen.
```

Der letzte Absatz begrenzt den **ausführenden Installationsagenten**. Die
Veröffentlichung dieser Zuschauerunterlagen ist davon unabhängig. Die Unterlagen
erteilen keine pauschale Installationsfreigabe auf einem vorhandenen Referenzserver.
