# Folge 24 – Wo wird lokale KI angeschlossen?

Diese Übersicht wird nur erklärt. Kein Installer, Neustart oder Modellwechsel
ist Teil der Grundlagenfolge.

## Topologie

OpenClaw und Hermes können in ihren vorhandenen VMs bleiben. Ein separater
AMD-Rechner führt das Modell aus. Alternativ laufen Agent und Runtime auf
demselben Rechner. Eine normale VM bekommt nicht automatisch Zugriff auf die
Host-GPU; GPU-Durchreichung wäre ein eigener Einrichtungsauftrag.

| Stelle | Typischer Ort | Was wird hinterlegt? |
| --- | --- | --- |
| OpenClaw | `~/.openclaw/openclaw.json` | Provider, `baseUrl`, API-Protokoll, Modell-ID und Standardmodell |
| Hermes | `~/.hermes/config.yaml` | `model.provider`, `model.base_url`, `model.default`, Kontext |
| Hermes-Geheimnisse | `~/.hermes/.env` | Nur tatsächlich benötigte Zugangsdaten |
| Inferenzserver | Runtime-Dienst und Modellprofil | Bind-Adresse, geladene Gewichte, Kontext und Parallelität |

Die tatsächlichen Pfade des laufenden Dienstbenutzers prüfen. Profile, Container
und Umgebungsvariablen können andere Pfade verwenden. Nicht die Konfiguration
des SSH-Benutzers ändern, wenn der Agent unter einem anderen Benutzer läuft.

OpenClaw hat einen nativen Ollama-Provider. Dieser verwendet eine Basis-URL
**ohne `/v1`**. Hermes wird im Beispiel als Custom-Provider mit
**`/v1`** angeschlossen. Beide können denselben Inferenzserver verwenden;
die API-Protokolle dürfen trotzdem nicht verwechselt werden.
Siehe [OpenClaw/Ollama](https://docs.openclaw.ai/providers/ollama) und
[Hermes-Provider](https://hermesagent.com/docs/integrations/providers).

`127.0.0.1` bedeutet immer den Rechner bzw. Netzwerk-Namensraum des aufrufenden
Prozesses. In der Agenten-VM ist das nicht der AMD-Host. In Folge 25 verwenden
wir deshalb bei getrennten Maschinen einen abgesicherten SSH-Tunnel.

## Vor der Einrichtung beantworten

1. Welcher Rechner, welches Betriebssystem, wie viel RAM und freier Speicher?
2. Welche Runtime-Version unterstützt Modell und AMD-GPU gemeinsam?
3. Welcher Modelltag, welche Quantisierung und welcher effektive Kontext?
4. Wo läuft jeder Agent, wie erreicht er den Modellserver?
5. Welche Cloud-Nebenfunktionen bleiben erlaubt, welche müssen lokal bleiben?
6. Wer darf neu starten, wie lange darf die Unterbrechung dauern?
7. Wie wird die letzte funktionierende Konfiguration wiederhergestellt?

## Was aus früheren Folgen bewusst erhalten bleibt

- Noob2Claw-Auftragsverwaltung und Agentenidentitäten: kein zweiter Client.
- Wiki-, Kanban- und externe MCP-Zugänge: keine neuen Tokens für den Modellwechsel.
- Sprachpipeline: Text-KI ist kein Ersatz für STT/TTS aus Folge 21.
- Mastercron aus Folge 20: Inferenz ist ein dauerhaft laufender Dienst, kein
  minütlich neu gestartetes Modell und kein zusätzlicher PHP-Cronjob.
- Vorhandene Cloud-Konfiguration: sichern; keine automatische Cloud-Ausweichroute
  aktivieren, wenn das Ziel lokale Verarbeitung ist.

In [Folge 25](../folge_25_lokale_ki_einsetzen/README.md) werden diese Entscheidungen
in einen Agentenauftrag, Konfigurationsbeispiele und eine Abnahme überführt.
