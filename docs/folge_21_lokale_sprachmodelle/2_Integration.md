# Folge 21 – Noob2Claw-Anbindung

## Backend-Bedienung

Unter Integrationen den Anbieter „Lokaler Audioserver“ anbieten. Der Benutzer
trägt Server-Basisadresse und API-Token ein und klickt „Verbindung testen“.
Danach separat „Transkription testen“ und „Sprachausgabe testen“. Erst nach
erfolgreichen Tests lassen sich STT und TTS ausdrücklich als Standard wählen.
Das Textmodell und dessen Anbieter bleiben unverändert.

Einstellungen: Name, aktiv, Basisadresse ohne `/v1`-Suffix, maskiertes Token,
STT-Modell `whisper-large-v3`, TTS-Modell `cosyvoice-3`, begrenzte Timeouts und Uploadlimits.
Ein leeres Passwortfeld beim Bearbeiten überschreibt das vorhandene Token nicht.
Stimmen ausschließlich aus `GET /v1/voices` laden (`voices` enthält eine Liste
von Namen). Keine privaten Stimmen im Tutorial vorgeben. STT unterstützt das
Feld `language`, beispielsweise `de`. Für TTS zunächst MP3 und Tempo 1.0 nutzen.

## Bestätigter Clientvertrag

Alle Aufrufe serverseitig mit `Authorization: Bearer <TOKEN>`.
Health/Ready dürfen für lokale Dienstprüfungen ohne Token verfügbar sein;
extern nur für berechtigte Überwachung erreichbar machen. Alle `/v1`-Aufrufe
benötigen Authentifizierung.

| Aktion | Anfrage | Erwartete Antwort |
| --- | --- | --- |
| Prozess prüfen | `GET /health` | 200, JSON `{"ok":true}`; keine Inferenzgarantie |
| Bereitschaft prüfen | `GET /ready` | 200 bei verfügbaren Komponenten; sonst 503 |
| Modelle prüfen | `GET /v1/models` | JSON `data` mit Modellobjekten und `id` |
| Stimmen lesen | `GET /v1/voices` | JSON `voices` mit Stimmnamen |
| Transkribieren | `POST /v1/audio/transcriptions`, multipart: `model=whisper-large-v3`, `file`, `language=de`, `response_format=json` | JSON mit `text` |
| Sprache erzeugen | `POST /v1/audio/speech`, JSON `{"model":"cosyvoice-3","input":"Guten Tag.","voice":"<freigegebene Stimme>","response_format":"mp3"}` | Binäre Audiodaten, `audio/mpeg` |

Der geprüfte Speech-Gateway liefert TTS binär, nicht als Base64-JSON.
HTTP-Erfolg allein genügt nicht: Content-Type und tatsächliche Abspielbarkeit prüfen.
Auf AMD wird die API-Kennung `whisper-large-v3` im Gateway auf das installierte
whisper.cpp-large-v3-Modell abgebildet. Der frühere NVIDIA-Server verwendete dafür
`Systran/faster-whisper-large-v3`; dieses Backenddetail ist keine Clientvorgabe.
Die öffentliche API bleibt bei der AMD-Umstellung unverändert.
WAV und PCM sind im Gateway vorgesehen; PCM-Streaming ist ein späterer Ausbau,
nicht Voraussetzung der ersten Folge. Es ist kein vollständiger Realtime-Voice-Chat.
Modell und Stimme im Adapter gegen die freigegebene Liste validieren; eine
unbekannte Stimme darf nicht unbemerkt durch eine andere ersetzt werden.
Der Referenzgateway besitzt einen Default-Stimmen-Fallback; den bewusst vermeiden.

Für die Neuimplementierung gilt zusätzlich: `/ready` prüft geladene/verfügbare
Modelle und Stimmkonfiguration, nicht nur einen erreichbaren Dokumentationspfad.
Die zuvor beobachtete Referenzprüfung ist schwächer; nicht unverändert übernehmen.
Unbekannte Modelle/Stimmen kontrolliert ablehnen. Fehler als JSON
`{"error":{"code":"...","message":"..."}}` ausgeben: 400 ungültige Eingabe,
401 fehlende/ungültige Authentifizierung, 413 Größenlimit, 429 Überlast,
502 Backendfehler und 504 Timeout. Keine internen Pfade oder Secrets in Meldungen.

## Einrichtung in der bestehenden Noob2Claw-Instanz

Der Agent muss diese Schritte nicht nur beschreiben, sondern nach Freigabe am
angegebenen Anwendungsziel durchführen:

1. Tatsächliche Integrationsregistry, Speicherdienste, Einstellungsformulare und
   Audioaufrufe aus Folge 17/18 ermitteln. Keine Tabellennamen oder Konfigurations-
   dateien erfinden. Prüfen, ob der Anbieter bereits vorhanden ist, und ihn erweitern.
2. Neue Anbieterdefinition `lokaler_audio_server` und benötigte Schemaergänzungen
   versionsgeführt einbauen. Falls ein funktionsgleicher Anbieter existiert,
   vorhandene Einträge erhalten und die Zuordnung dokumentieren, keine Duplikate.
3. Einstellungenformular gemäß obigem Vertrag erstellen: URL, geheimer Token,
   STT-Modell, TTS-Modell, erlaubte Stimme, Limits und Aktivstatus. Methoden für
   Modelle, Stimmen, Transkription und Sprachausgabe in die vorhandene Vermittlung
   einhängen. Audio- und Textfähigkeiten getrennt lassen.
4. Konkreten Integrationseintrag über vorhandene interne Speicherfunktionen oder
   die berechtigte Administration anlegen. Token serverseitig sicher übernehmen,
   nicht als Klartext an den Browser oder im Bericht ausgeben. Falls kein sicherer
   automatisierter Geheimnistransfer möglich ist, genau diesen Schritt dem Admin
   überlassen und nicht die gesamte Einrichtung als abgeschlossen melden.
5. Vom Webserver aus die effektive API-Adresse und Zertifikatsprüfung testen.
   `/v1` genau einmal anhängen. Proxy-Basis mit Pfadpräfix korrekt normalisieren.
   Proxies dürfen Authentifizierung nicht versehentlich entfernen.
6. Im Backend getrennt Verbindung, Transkription und TTS testen. Ein Verbindungstest
   allein aktiviert den Anbieter noch nicht als Standard. Testergebnisse anzeigen,
   private Audios nur für ihren berechtigten Benutzer abrufbar speichern.
7. Nach bestandenen Tests die genehmigten STT-/TTS-Zuweisungen umstellen. Den
   bisherigen Zustand und Agenten-Overrides dokumentieren. Keine Textmodelle,
   MCP-Verbindungen oder andere Fähigkeiten überschreiben.
8. Sprachchat und Jarvis prüfen: Mikrofon → eigener Server → bearbeitbarer Text;
   Antwort → eigener Server → Browseraudio. HTTPS und Mikrofonberechtigung im
   Browser beachten. Kein Token im Frontend und kein direkter Browserzugriff
   auf die private Speech-API.

Konfigurationsbeispiel (logisch, **kein** blind importierbares Datenbankschema):

```json
{
  "anbieter": "lokaler_audio_server",
  "basisadresse": "https://speech.example.invalid",
  "stt_modell": "whisper-large-v3",
  "tts_modell": "cosyvoice-3",
  "stimme": "demo",
  "faehigkeiten": ["speech_to_text", "text_to_speech"],
  "aktiv": false
}
```

`demo` ist ein Platzhalter und muss durch eine freigegebene, tatsächlich gelistete
Stimme ersetzt werden. API-Token absichtlich ausgelassen. Feldnamen auf das
reale Schema abbilden. Erst nach Tests aktivieren und explizit zuweisen.

## Anschluss an die bestehende Architektur

- Adapterfunktionen `transkribiere_audio`, `generiere_sprache`, `modelle` in den
  bestehenden Integrationsvertrag einbinden. Bestehende Fähigkeiten und zentrale
  Aufrufvermittlung verwenden, keine parallele Anbieterlogik im Chatcontroller.
- Rückgabe nach bestehendem Envelope: `erfolg`, `status`, `faehigkeit`,
  `anbieter`, `integration_eintrag_id`, `text`, `dateien`, `modell`, `fehlercode`,
  `meldung`, `wiederholbar`, `dauer_ms`, `request_id`.
- Immer den ausdrücklich gewählten Integrationseintrag verwenden. Keine Suche
  nach dem neuesten Eintrag als impliziten Ersatz und kein anderer Audioanbieter
  bei Timeout, fehlender Stimme oder deaktivierter Integration.
- Ein bereits agentenspezifisch gesetzter Cloud-Audioanbieter überschreibt einen
  globalen Standard möglicherweise: alle Agenteneinstellungen sichtbar prüfen
  und ausdrücklich umstellen. Keine verdeckte Massenänderung.
- Transkription landet zunächst als bearbeitbarer Entwurf im Chat-Eingabefeld.
  Erst „Senden“ übergibt den Text an das gewählte Chatmodell.
- Sprachdateien über geschützte lokale Datei-IDs bereitstellen, nicht über
  öffentliche Upload-URLs. Rechte beim Abruf erneut prüfen.
- API-JSON ist UTF-8; vorhandene UI-Zeichensatzgrenzen kontrolliert konvertieren.

## Schutz und Betrieb

Bestehende Login-, Objektberechtigungs- und CSRF-Prüfungen beibehalten. Nur
autorisierte Admins ändern das Ziel oder Token. Token nie an Browser, Logs oder
Fehlermeldungen ausgeben. Serverseitig MIME, Dateigröße, Audiodauer und Eigentümer
prüfen; keine vom Benutzer übergebenen lokalen Pfade öffnen.

Für interne Adressen nur das konfigurierte Ziel mit festem Host/Port zulassen,
nicht die SSRF-Prüfung global abschalten. Redirects deaktivieren, Loopback und
Metadatenziele sperren, aufgelöste Zieladressen prüfen. Zertifikate verifizieren.
Verbindungs- und Gesamtzeit begrenzen; Vorschlag 5 bzw. 300 Sekunden mit passend
konfigurierten Webserverlimits oder vorhandener asynchroner Jobverwaltung.
Bei unklarem Timeout nicht automatisch erneut generieren und Jobs verdoppeln.

Modelllisten cachen, im UI niemals bei jedem Seitenaufruf blockierend abfragen.
Ein Cacheausfall darf keine erfundenen Modelle als erfolgreich erkannt anzeigen.
Parallelität begrenzen, Überlast klar melden. Logs enthalten nur technische
Metadaten, keine Tonaufnahmen, Texte oder Tokens. Aufbewahrung und Löschung der
Audiodateien explizit regeln.

Für Audioaufrufe keinen neuen System-Cronjob anlegen. Ein dauerhaft laufender
Modelldienst ist kein Cronjob. Falls der verifizierte Gateway eine eigene Queue
benutzt, deren Worker separat dokumentieren. Noob2Claw-Aufräumjobs gehören in
den vorhandenen Mastercron aus Folge 20, nicht in doppelte Crontab-Einträge.
