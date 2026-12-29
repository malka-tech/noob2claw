# Folge 25 – Die Agenten konfigurieren

## Vor jeder Änderung

Runtime und Modell müssen bereits antworten. Aktive Agentenprofile, Dienstkonto,
Versionsnummern und tatsächliche Konfigurationspfade ermitteln. Die bestehenden
Dateien geschützt sichern. Die Ausschnitte unten **zusammenführen**, niemals die
vollständige Datei durch ein Beispiel ersetzen. Keine doppelten JSON-/YAML-Schlüssel.
Neue Einstellungen mit der installierten Version validieren; ältere Versionen
können andere Felder besitzen. Kein stilles Upgrade als Reparatur.

## OpenClaw

In der regulären Installation liegt die Konfiguration unter
`~/.openclaw/openclaw.json`. Das folgende JSON ist ein **Merge-Ausschnitt** für
das in dieser Folge erzeugte Profil. Erst den Provider ergänzen und prüfen,
danach `primary` umstellen. Den aktuellen Standard vorher notieren.

```json
{
  "models": {
    "mode": "merge",
    "providers": {
      "ollama": {
        "baseUrl": "http://127.0.0.1:11434",
        "apiKey": "ollama-local",
        "api": "ollama",
        "timeoutSeconds": 300,
        "maxTokens": 2048,
        "models": [
          {
            "id": "noob2claw-qwen4:local",
            "name": "Qwen4 lokal – Noob2Claw",
            "reasoning": true,
            "input": ["text"],
            "contextTokens": 65536,
            "params": {
              "num_ctx": 65536,
              "keep_alive": "15m"
            }
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "ollama/noob2claw-qwen4:local",
        "fallbacks": []
      }
    }
  }
}
```

Das native Protokoll und die Schreibweise `baseUrl` sind wichtig; kein `/v1`
an diese URL anhängen. Der Beispiel-Key authentifiziert keinen öffentlichen
Server. Konfiguration nach den aktuellen
[OpenClaw-Rezepten](https://docs.openclaw.ai/providers/ollama/recipes).
`input: ["text"]` begrenzt den Umfang dieser Folge bewusst auf Text.

Einzelne Agenten können eigene Modellvorgaben besitzen; ein geändertes Default
überschreibt diese nicht automatisch. Eine vorhandene Modell-Allowlist muss den
neuen Eintrag erlauben. MCP-Freigaben werden nicht erweitert.

```bash
openclaw --version
openclaw models list
openclaw models status
openclaw doctor
```

CLI-Hilfe für die installierte Version prüfen. Nach erfolgreicher Validierung
und Testsession kann der Standard alternativ gezielt gesetzt werden:

```bash
openclaw models set ollama/noob2claw-qwen4:local
```

Neustart/Reload nur nach dem tatsächlich verwendeten Betriebsverfahren und im
Wartungsfenster. Eine neue Session öffnen und den ausgewählten Provider prüfen;
eine bestehende Session kann noch ihre eigene Modellwahl haben.

## Hermes

In `~/.hermes/config.yaml` den bestehenden `model`-Block gezielt ergänzen:

```yaml
model:
  default: "noob2claw-qwen4:local"
  provider: custom
  base_url: "http://127.0.0.1:11434/v1"
  api_key: "ollama-local"
  context_length: 65536
  ollama_num_ctx: 65536
```

Hier gehört `/v1` zur URL. Der Modellname ist der vom Server gelieferte Name,
**ohne** OpenClaws Providerpräfix `ollama/`. Hermes beschreibt die Felder unter
[Modellanbietern](https://hermesagent.com/docs/integrations/providers).
Der aktuelle lokale Hermes-Pfad erwartet mindestens 64K Kontext; deshalb
übernehmen wir nicht unbesehen ein kleines 8K-Demoprofil.
Quelle: [Hermes-FAQ für lokale Modelle](https://hermesagent.com/docs/reference/faq).

Bei einem authentifizierenden Proxy gehört der echte Schlüssel in die geschützte
Hermes-Umgebung, etwa als `HERMES_MODEL_API_KEY`; im YAML nur eine Referenz wie
`${HERMES_MODEL_API_KEY}`. Diese Variable muss im richtigen Dienstprofil gesetzt
sein. Für den gezeigten Loopback-Ollama-Server ist der Wert nur ein Platzhalter.

```bash
hermes --version
hermes config check
hermes doctor
```

Alternativ führt `hermes model` durch „Custom endpoint“. Danach die gespeicherten
Felder kontrollieren. Es ersetzt nicht die Prüfung der effektiven Serverkontexte.
Konfigurationsausgaben können Zugangsdaten enthalten: nicht ungeprüft teilen.
Nach der Änderung eine neue Session starten; gegebenenfalls den betroffenen
Gateway kontrolliert neu starten. Quelle zu Pfaden und Profilverhalten:
[Hermes-Konfiguration](https://hermesagent.com/docs/user-guide/configuration).

## Nicht beim Hauptmodell aufhören

Für **jeden** Agenten eine kleine Routingliste im privaten Abnahmebericht führen:

| Funktion | Ziel prüfen | Entscheidung |
| --- | --- | --- |
| Hauptchat | lokaler Modellserver | muss lokal funktionieren |
| Zusammenfassung / Titel | eigener oder geerbter Provider | lokal routen oder deaktivieren |
| Unteragenten | eigene Modellvorgaben | keine unbemerkte externe Route |
| Memory / Embeddings | separates Embeddingmodell | lokal separat einrichten oder Funktion begrenzen |
| STT / TTS | Audiointegration aus Folge 21 | bleibt getrennt; Status ehrlich nennen |
| Websuche / externe MCP-Dienste | ausdrücklich erlaubte externe Ziele | nicht als offline bezeichnen |
| Fehler-Fallbacks | Haupt- und Nebenmodellketten | für Local-only keine Cloudroute |

Bei Hermes existieren eigene Nebenaufgaben- und Fallback-Konfigurationen. Diese
in der installierten Version prüfen; ein leerer Haupt-Fallback ist keine Garantie
für alle Nebenfunktionen. Siehe [Hermes-Fallbacks](https://hermesagent.com/docs/user-guide/features/fallback-providers).

## Selbstumstellung ohne sich auszusperren

1. Bestehenden Agenten für Bestandsaufnahme und Einrichtung weiterverwenden.
2. Direkten lokalen Endpunkt und danach eine getrennte Testsession prüfen.
3. Bereinigten Diff und genaues Wiederherstellungsverfahren bereithalten.
4. Nur einen Agenten umstellen; unabhängige SSH-Sitzung offen halten.
5. Den eigenen Neustart erst als letzten Schritt auslösen. Kein fortlaufender
   Auftrag darf voraussetzen, dass er seinen eigenen Neustart überlebt.
6. Wiederanlauf von außen prüfen, erst danach den zweiten Agenten ändern.

Das ist eine kontrollierte Selbstkonfiguration, keine Garantie auf autonome
Fehlerheilung. Der Benutzer muss bei ausbleibendem Neustart den alten Stand
wiederherstellen können, ohne die defekte KI dafür zu benötigen.
