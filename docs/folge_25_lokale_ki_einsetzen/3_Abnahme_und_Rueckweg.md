# Folge 25 – Abnahme, Betrieb und Rückweg

Die folgenden Tests sind **auszuführen**, nicht bereits bestanden. Ein
Dokumentations-Commit belegt keine Installation auf dem Ryzen-Rechner.

## Abnahmekriterien

| Test | Erwartetes Ergebnis / Nachweis |
| --- | --- |
| Hardware | tatsächlicher Ryzen, RAM, GPU, OS und Kernel erfasst |
| Runtime | Version, Modelltag und Digest gespeichert; kein Cloudmodell |
| GPU | Runtime-Log und Laufstatus belegen GPU-Offload, nicht nur eine Antwort |
| Speicher | Profil mit 65.536 Kontexttokens geprüft, Reserve bleibt; kein OOM |
| Direkte Antwort | verständlicher deutscher Antworttext am nativen Endpunkt |
| Kompatible API | Hermes-Endpunkt liefert Modellliste und Chatantwort |
| Streaming | erste Inhaltsausgabe und Abschluss beobachtet, kein endloser Stream |
| OpenClaw | neue Session verwendet nachweislich lokalen Provider |
| Hermes | neue Session verwendet nachweislich lokalen Custom-Endpunkt |
| MCP-Runde | lesender Wiki-Aufruf, echtes Ergebnis, darauf gestützte Antwort |
| Grenzen | bestehende Toolrechte bleiben unverändert; keine pauschalen Freigaben |
| Nebenwege | Routingliste vollständig; externe Dienste ausdrücklich gekennzeichnet |
| Ausfall | ausgeschalteter Testendpunkt führt zu verständlichem Fehler, nicht Cloudfallback |
| Wiederanlauf | Runtime, gegebenenfalls Tunnel und beide beauftragten Agenten kommen wieder |
| Regression | Noob2Claw-Aufträge, bestehende MCP-Zugänge und Mastercron bleiben intakt |
| Rückweg | Wiederherstellung am Testprofil durchgeführt und dokumentiert |

Bei der Kontextprüfung ausreichend lange, nicht vertrauliche Testeingaben
verwenden. Tatsächlich angenommene Tokenzahl und Runtime-Kontext protokollieren;
eine Ein-Satz-Anfrage bestätigt keine 64K-Kapazität. Zunächst nur ein aktiver
Auftrag. Zwei Agenten können nacheinander denselben Server nutzen; parallele
Belastbarkeit ist ein zusätzlicher Test und wird nicht vorausgesetzt.

## Direkter Hermes-API-Test

Bei SSH-Tunnel den Port auf 11435 ändern:

```bash
curl --fail --silent --show-error http://127.0.0.1:11434/v1/models
curl --fail --silent --show-error --max-time 300 \
  http://127.0.0.1:11434/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"noob2claw-qwen4:local","messages":[{"role":"user","content":"Erkläre einen Token in einem Satz."}],"max_tokens":512,"stream":false}'
```

Das Protokollformat bedeutet nicht, dass die Anfrage an OpenAI geht.
Entscheidend ist der Host der Basis-URL. Die Runtime dokumentiert diese API unter
[Ollama-Kompatibilität](https://docs.ollama.com/api/openai-compatibility).

## MCP konkret prüfen

Einen vorhandenen, freigegebenen Wiki-Testartikel mit einem eindeutig prüfbaren
Inhalt verwenden. Den Agenten bitten, genau diesen Inhalt über das vorhandene
Wiki-Werkzeug zu lesen und mit Quellenverweis zusammenzufassen. In den
Werkzeugprotokollen kontrollieren: korrekter Toolname und Argumente, tatsächliche
Ausführung, Ergebnisübernahme und darauf basierende Folgeantwort.

Ein als Text ausgegebenes JSON oder „Ich habe das Wiki gelesen“ reicht nicht.
Der MCP-Server bleibt die Rechteinstanz. Keine neuen Zugriffstokens, keine
ERP-Buchung und kein Versand als Demonstration.

## Messwerte ohne Scheingenauigkeit

Für drei gleiche, bereinigte Testanfragen kalt/warm getrennt notieren:
Modell/Digest, Kontext, Eingabe- und Ausgabetokens, Ladezeit, Prefill-Zeit,
Decode-Zeit, erste sichtbare Ausgabe, Gesamtdauer, GPU-Status und maximalen Speicher.
Nicht gemessene Werte als „nicht gemessen“ stehen lassen.

Die native Ollama-Antwort kann `prompt_eval_count`, `prompt_eval_duration`,
`eval_count`, `eval_duration` und `load_duration` liefern. Bei Dauerwerten in
Nanosekunden gilt, sofern der Nenner positiv ist:

```text
Prefill tokens/s = prompt_eval_count / (prompt_eval_duration / 1e9)
Decode tokens/s  = eval_count / (eval_duration / 1e9)
```

Quelle: [Ollama-Chatantwort](https://docs.ollama.com/api/chat).
TTFT separat während Streaming messen; weder HTTP-Header noch eine leere
Startnachricht sind ein Inhaltstoken. Reasoning und sichtbaren Antworttext
getrennt behandeln. Keine fremden Benchmarks in eigene Messwerte umetikettieren.

## Häufige Fehler

| Symptom | Zuerst prüfen |
| --- | --- |
| Verbindung verweigert | Dienst, Bind-Adresse, falsches localhost, Tunnel |
| Modell nicht gefunden | `/api/tags`, exakter Profilname, anderer Server |
| CPU statt GPU | Backend/Release, AMD-Treiber, Gerätezugriff des Dienstkontos |
| Speicherfehler | tatsächlicher Kontext, parallele Anfragen, andere Prozesse |
| Tools erscheinen als Text | API-Protokoll, Chattemplate, Modell-/Runtime-Unterstützung |
| Hermes verweigert Start | wirklich bereitgestelltes Kontextfenster, kein falsches Maximum |
| Sehr lange erste Antwort | kaltes Laden, langer Prefill, Reasoning, Warteschlange |
| Weiter externe Anfragen | Nebenmodelle, Embeddings, Session-Override, Fallbacks |

Nicht mit unbegrenzten Timeouts, aufgehobenen Rechten oder automatischem
Cloudwechsel kaschieren. Ursache benennen und Umfang begrenzen.

## Rückweg

Vor Änderungen genaue Backup-Pfade und geänderte Felder notieren. Bei Fehlschlag:

1. Neue Aufträge an den betroffenen Agenten pausieren, laufende Arbeit sichern.
2. Nur die geänderten Modell-/Providerfelder aus dem Backup wiederherstellen;
   zwischenzeitliche Änderungen anderer Benutzer nicht überschreiben.
3. Vorherigen Provider und seine gewünschte Fallbackpolitik wieder aktivieren.
4. Konfiguration validieren, kontrolliert neu starten, neue Testsession prüfen.
5. Neue Runtime/Tunnel nur stoppen, wenn keine anderen Nutzer davon abhängen.
   Modellgewichte und Logs nicht ungefragt löschen.

Vorhandene Cloud-Zugangsdaten bleiben geschützt für einen **manuellen** Rückweg
erhalten. Ohne erlaubten Cloudbetrieb bedeutet ein Ausfall: anhalten und melden.

## Privates Abnahmeprotokoll

```text
Datum / Bearbeiter:
Zielhost und Agentenprofile (nicht öffentlich):
OS / Kernel / GPU / RAM:
AMD-Stack / Ollama / OpenClaw / Hermes-Version:
Qwen4-Tag / Digest / Profil:
Effektiver Kontext / Parallelität / Speicherreserve:
Konfigurations- und Backup-Pfade:
Runtime-/Tunnel-/Agentendienst und Wiederanlauf:
Bestandene Tests mit Beleg:
Fehlgeschlagene oder nicht durchgeführte Tests:
Externe Restfunktionen:
Messwerte und Messbedingungen:
Rückweg getestet:
Status: vorbereitet / installiert / gestartet / abgenommen
```

Keine Tokens, vollständigen Konfigurationsdateien, persönlichen Chats oder
private Wiki-Inhalte veröffentlichen. Nach Updates Modell-, Tool- und
Wiederanlauftests wiederholen; keine automatische unbeaufsichtigte Migration.
