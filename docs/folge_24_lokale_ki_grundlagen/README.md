# Noob2Claw – Folge 24: Lokale KI betreiben – Grundlagen

Diese Folge erklärt lokale Text-KI, ohne etwas zu installieren oder bestehende
Agenten umzustellen. Anschließend kann man die Einrichtung aus
[Folge 25](../folge_25_lokale_ki_einsetzen/README.md) verstehen und einem Agenten
einen klar begrenzten Installationsauftrag geben.

## Lernziele und Unterlagen

- [1_Grundlagen.md](1_Grundlagen.md): Modell, Runtime, Tokens, Prefill, Decode,
  Speicher und vollständiger Ablauf einer Anfrage.
- [2_Konfiguration_und_Entscheidungen.md](2_Konfiguration_und_Entscheidungen.md):
  Wo OpenClaw und Hermes angeschlossen werden und welche Entscheidungen vorher nötig sind.

## Roter Faden

1. Was läuft bisher in der Cloud, was soll künftig auf dem eigenen Rechner laufen?
2. Modell, Inferenz-Runtime und Agent auseinanderhalten.
3. Eine Anfrage vom Text über Tokens und Prefill bis zur Antwort verfolgen.
4. Hardware, Quantisierung und Kontext erklären – nicht nur Modellgröße vergleichen.
5. Die beiden Konfigurationsstellen zeigen, noch nichts verändern.
6. Übergang: In Folge 25 richtet ein vorhandener Agent die lokale Inferenz ein.

Ergebnis dieser Folge ist Verständnis, keine fertige Installation. Es gibt deshalb
bewusst keinen ausführenden Startprompt. Die Unterlagen sind das öffentliche
Begleitmaterial; kein internes Drehbuch und keine private Serverkonfiguration.

## Anschluss an die Serie

[Folge 5](../folge_5_openclaw_installieren/README.md) und
[Folge 6](../folge_6_hermes_installieren/README.md) installieren die Agenten.
[Folge 21](../folge_21_lokale_sprachmodelle/README.md) behandelt dagegen Audio:
Sprache erkennen und Sprache erzeugen. Das ist nicht dasselbe wie ein lokales
Textmodell. Dessen Wechsel ersetzt weder Audioanbieter noch MCP-Zugänge.

Die Agentenverwaltung aus [Folge 10](../folge_10_agenten_clients/README.md),
MCP aus [Folge 13](../folge_13_mcp/README.md) und
[Folge 23](../folge_23_externe_mcp/README.md) bleiben bestehen.
Diese Folge führt keinen zusätzlichen Noob2Claw-Menüpunkt und keinen Cronjob ein.

Quellenstand: 29.12.2026. Herstellerdokumentation kann sich ändern;
Installationsschritte gehören ausschließlich in Folge 25.
