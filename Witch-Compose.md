# Witch Compose

`witch-compose` startet die Python-Services des Projekts.
Die Datei `witch-compose` ruft `scripts/witch_compose.py` auf.

Das Tool erstellt für jeden Service eine eigene Python-Umgebung.
Das Tool nutzt Python 3.12 und `uv`.

## Voraussetzungen

- Installiere `uv`.
- Stelle sicher, dass Python 3.12 verfügbar ist.
- Führe die Befehle im Repository `TheWitch` aus.

## Services

| Name | Startbefehl | Aufgabe |
|---|---|---|
| `ai` | `python -m ArtificialIntelligence.main` | Startet AI Runtime und Debug UI. |
| `ip` | `python -m ImageProcessing.main` | Startet Kamera, Handtracking und Seat-Sensor. |
| `llm` | `ArtificialIntelligence/servers/llm/run.py` | Startet den Ollama-Service. |
| `tts` | `python -m ArtificialIntelligence.servers.tts.run` | Startet den Qwen3-TTS-Service. |
| `tts-design` | `python -m ArtificialIntelligence.servers.tts.design_voice` | Erstellt eine neue TTS-Stimme. |

## Start

```bash
# Startet alle Standard-Services: llm, ai, ip, tts
./witch-compose

# Startet ausgewählte Services
./witch-compose ai ip
./witch-compose llm tts

# Erstellt eine TTS-Stimme
./witch-compose tts-design
```

Unter Windows nutze `witch-compose.cmd` in `cmd.exe`.

```bat
witch-compose.cmd ai ip
```

Beim Start prüft das Tool die Python-Umgebung.
Bei Bedarf erstellt es die Umgebung und installiert die Abhängigkeiten.
Bei einer geänderten `requirements.txt` installiert es die Abhängigkeiten erneut.

Ein bereits laufender Service bleibt aktiv.
`witch-compose` startet ihn nicht erneut.

## Stoppen

Drücke `Ctrl+C`, um die Services dieses Aufrufs zu stoppen.

Nutze für bereits laufende Services:

```bash
./witch-compose kill ai ip
./witch-compose kill llm tts
```

Ohne Servicenamen beendet `kill` alle Standard-Services.

```bash
./witch-compose kill
```

## Python-Umgebungen

| Service | Umgebung |
|---|---|
| `ai` | `ArtificialIntelligence/.venv` |
| `ip` | `ImageProcessing/.venv` |
| `llm` | `ArtificialIntelligence/servers/llm/.venv` |
| `tts`, `tts-design` | `ArtificialIntelligence/servers/tts/.venv` |

Die Cache-Dateien von `uv` liegen in `.uv-cache` im Repository.
