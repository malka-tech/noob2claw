# Folge 21 – Umstellung und Abnahme

## Sichere Reihenfolge

Bestehende Audiozuweisungen sichern, neuen Eintrag zunächst ohne Standardrolle
anlegen und die einzelnen Tests ausführen. Anschließend nur STT/TTS auf den
lokalen Anbieter umstellen. Agentenspezifische Overrides separat kontrollieren.
Grok/OpenAI für Text nicht versehentlich deaktivieren. Rückweg ist eine bewusste
Wiederherstellung der alten Audiozuweisungen durch den Administrator, niemals
ein automatischer Cloud-Fallback.

## Prüfliste

- [ ] Referenzserver identifiziert, Installationsdateien und Versionen verifiziert.
- [ ] Ausgewählter Speech-Zielhost und Noob2Claw-Zielinstanz eindeutig bestätigt.
- [ ] Vollständiges Installationspaket vorhanden; erneuter Lauf erhält Daten/Secrets.
- [ ] GPU in beiden Modellcontainern und bei echter Inferenz geprüft; CPU nur
  nach ausdrücklicher Freigabe und als solche im Ergebnis dokumentiert.
- [ ] AMD-SKU, GPU/gfx-ID, Kernel, Vulkan und ROCm-/PyTorch-Kombination dokumentiert.
- [ ] STT nutzt das gewählte Vulkan-Gerät, TTS tatsächlich die geprüfte ROCm-
  Pipeline; CPU-Nebenkomponenten ausdrücklich ausgewiesen. NPU nicht behauptet.
- [ ] Gemeinsames RAM-Budget bei gleichzeitiger STT-/TTS-Last geprüft, kein OOM.
- [ ] Neuinstallation in freigegebener Testumgebung vollständig reproduziert.
- [ ] Gateway über geschützte Verbindung nur für berechtigte Clients erreichbar.
- [ ] Falsches/fehlendes Token wird abgewiesen; Geheimnisse erscheinen nirgends.
- [ ] Modellliste enthält die tatsächlich nutzbaren STT-/TTS-Kennungen.
- [ ] Kurze deutsche Testaufnahme wird nachvollziehbar transkribiert.
- [ ] Stille/leere/zu große/falsche Datei führt zu kontrolliertem Fehler.
- [ ] TTS-Test mit Umlauten, Zahlen und Satzzeichen liefert abspielbares Audio.
- [ ] JSON-Fehlerseite oder defekte Audiodaten werden nicht als Audio gespeichert.
- [ ] Berechtigungen verhindern Abruf fremder Sprachdateien.
- [ ] Transkript bleibt bearbeitbar; Senden erzeugt nur eine Chatnachricht.
- [ ] Agentenchat und Jarvis nutzen die gewählte lokale Audiointegration.
- [ ] Serverausfall zeigt einen Fehler, ohne Audio an Cloudanbieter zu senden.
- [ ] Zwei parallele Anfragen überschreiben keine Dateien und überlasten nicht
  unkontrolliert den Server; Queue oder Begrenzung funktioniert.
- [ ] Dienste starten nach Neustart; temporäre Dateien werden fristgerecht gelöscht.
- [ ] Vorher/Nachher-Zuordnung und manueller Rückweg dokumentiert.

## Was der Agent zum Abschluss liefern muss

Einen bereinigten Bericht in `ABNAHME.md` auf dem vereinbarten Projektziel ablegen:

| Bereich | Nachweis |
| --- | --- |
| Ziele | Bestätigte Server-/Instanzzuordnung ohne Zugangsdaten |
| Installation | OS, Runtime, Images/Digests, Modellrevisionen, GPU-Nutzung |
| Artefakte | Installationswurzel, geänderte Dateien, Migrationen und Backups |
| API | Erreichbarkeit vom tatsächlichen Webserver, Auth, Modelle, Stimmen |
| Audio | Freigegebene Testaufnahme, erwarteter/erkannter Text, abspielbare TTS-Ausgabe |
| Oberfläche | Sprachchat/Jarvis tatsächlich getestet oder konkret noch offen |
| Betrieb | Kalt-/Warmlaufzeit, Neustart, Limits, Löschung und Fehlerfälle |
| Umschaltung | Integrationseintrag, vorherige und neue Audiozuweisungen |
| Rückweg | Wiederherstellungsschritte und deren Prüfung |

Nur gemessene Zeiten und tatsächlich ausgeführte Tests eintragen. Bei fehlendem
Browserzugang den GUI-Test offen lassen; API-Erfolg ist kein Browsernachweis.
„Installiert“ erst bei vorhandenen Artefakten, „betriebsbereit“ erst nach echter
Inferenz und „vollständig integriert“ erst nach erfolgreicher Anwendungskette.
Ist Produktivumstellung nicht freigegeben, bleibt der bestehende Standard aktiv.

Stand 29.12.2026: Hostidentität, Containerstatus, Build-/Compose-Dateien und
Health/Ready-Antworten des historischen NVIDIA-Referenzservers lesend geprüft.
Dessen TTS-Container meldete keine nutzbare CUDA-GPU. Der neue AMD-Zielhost ist
noch nicht geprüft; dieser alte Befund beschreibt nicht seinen Zustand.
Keine neue Audioinferenz und keine Noob2Claw-End-to-End-Abnahme ausgeführt.
Vor der Vorführung GPU-Nutzung und Modelle mit echten Anfragen nachweisen.

Ein späterer Prüfbericht nennt Commit, Versionen,
Testfälle, Ergebnis, Laufzeit, Last und verbleibende Grenzen. Keine Häkchen allein
aufgrund einer geschriebenen Anleitung setzen. Für den Nachweis „kein Cloud-Audio“
auch serverseitige Verbindungsmetadaten prüfen, nicht nur den UI-Anbieternamen.
Ersteinrichtung kann Internetzugriff zum Modelldownload benötigen; Inferenz ohne
externen Dienst muss anschließend separat getestet werden.
