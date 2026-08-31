# Deployment

Das System nutzt drei Rollen.
Jede Rolle kann auf einem eigenen Rechner laufen.

| Rolle | Service | Aufgabe |
|---|---|---|
| Jetson | `ip` | Kamera, Handtracking, Seat-Sensor und LEDs |
| AI-PC | `ai` | AI Runtime, State Machine, Debug UI und Audioausgabe |
| KI-Server | `llm`, `tts` | Lokales Sprachmodell und Text-to-Speech-Modell |

Unreal kann auf dem AI-PC oder auf einem weiteren Rechner laufen.

## Netzwerk

Jeder Rechner hat eine eigene `.env`-Datei. Verwende feste IP-Adressen oder feste DHCP-Leases. Alle Verbindungen nutzen TCP.

| Quelle | Ziel | Port | Zweck |
|---|---|---:|---|
| Jetson | AI-PC | `8081` | Hand-, Personen-, Video- und ROI-Events |
| Unreal-PC | AI-PC | `8081` | Szenen- und Analyseevents |
| Browser | AI-PC | `8080` | Debug UI |
| AI-PC | KI-Server | `10032` | LLM |
| AI-PC | KI-Server | `10033` | TTS |

Die AI Runtime nutzt `/ws/ip-ai` für Image Processing.
Sie nutzt `/ws/ai-3d` für Unreal.

### `.env` einrichten

Setze auf dem KI-Server die Ports der dort gestarteten Dienste:

```dotenv
WITCH_LLM_PORT=10032
WITCH_TTS_PORT=10033
```

Setze auf dem AI-PC die eigenen Ports und die Adresse des KI-Servers. `10.50.60.111` ist hier nur ein Beispiel.

```dotenv
WITCH_AI_UI_PORT=8080
WITCH_AI_PORT=8081
WITCH_LLM_HOST=10.50.60.111
WITCH_LLM_PORT=10032
WITCH_TTS_HOST=10.50.60.111
WITCH_TTS_PORT=10033
```

Setze auf dem Jetson die LAN-IP des AI-PCs:

```dotenv
WITCH_AI_HOST=192.168.55.100
WITCH_AI_PORT=8081
```

Wenn AI Runtime und Image Processing auf demselben Rechner laufen, verwende `WITCH_AI_HOST=127.0.0.1`.

### Firewall

Erlaube auf dem AI-PC eingehend TCP `8081` vom Jetson und vom Unreal-PC. Erlaube TCP `8080` nur, wenn die Debug UI von einem anderen Rechner erreichbar sein muss.
Erlaube auf dem KI-Server eingehend TCP `10032` und `10033` nur vom AI-PC. Öffne diese Ports nicht für andere Netze.

Prüfe eine Verbindung von Windows aus mit:

```powershell
Test-NetConnection 192.168.55.100 -Port 8081
```

Prüfe sie unter Linux mit:

```bash
nc -zv 192.168.55.100 8081
```

Ersetze die Beispiel-IP jeweils durch die IP des Zielrechners.

### Unreal

Wenn Unreal nicht auf dem AI-PC läuft, ändere die WebSocket-Adresse im `TheWitchClient` auf:

```text
ws://<AI-PC-IP>:8081/ws/ai-3d
```

Siehe [3D / Unreal](3D-Unreal).

## Startreihenfolge

1. Starte auf dem KI-Server `llm` und `tts`.
2. Starte auf dem AI-PC `ai`.
3. Starte auf dem Jetson `ip`.
4. Starte Unreal.
5. Prüfe Debug UI und WebSocket-Verbindungen.

Auf dem KI-Server nutze eine `tmux`-Session.
So bleiben `llm` und `tts` nach dem Schließen des Terminals aktiv.

```bash
tmux new -s thewitch
./witch-compose llm tts
```

Nutze auf dem AI-PC:

```bash
./witch-compose ai
```

Nutze auf dem Jetson:

```bash
./witch-compose ip
```

Siehe [Witch Compose](Witch-Compose) für alle Start- und Stoppbefehle.

## Audio

Die AI Runtime gibt TTS-Audio an Lautsprecher und Virtual Cable aus.
Unreal nutzt das Virtual Cable für Lip-Sync.

Setze `WITCH_VIRTUAL_CABLE_NAME` auf den Namen des Audio-Geräts.
Nutze `WITCH_SPEAKER_DELAY_SECONDS` und `WITCH_AUDIO_PREBUFFER_SECONDS` für die Audio-Synchronisation.

### Windows

Installiere [VB-CABLE](https://vb-audio.com/Cable/). Starte Windows danach neu.
Setze `WITCH_VIRTUAL_CABLE_NAME` auf den Namen des VB-CABLE-Ausgabegeräts, zum Beispiel `CABLE Input (VB-Audio Virtual Cable)`.

### Linux

Das Projekt enthält ein [Skript für PipeWire und PulseAudio](https://github.com/hs-duesseldorf/TheWitch/blob/main/scripts/setup_linux_virtual_audio.sh). Führe es im Repository aus:

```bash
./scripts/setup_linux_virtual_audio.sh
```

Das Skript erstellt den Ausgabekanal `VirtualCable` und den Eingabekanal `VirtualCable-input`. Setze danach `WITCH_VIRTUAL_CABLE_NAME=VirtualCable`.
Auf Ubuntu installiert bei Bedarf `sudo apt install pulseaudio-utils` die benötigten Audio-Werkzeuge.

## Hardware-Konfiguration

Der Jetson nutzt diese Variablen:

| Variable | Zweck |
|---|---|
| `WITCH_CAMERA_SOURCE` | Kamera-Index |
| `WITCH_LD2410S_PORT` | Serieller Port des LD2410S |
| `WITCH_LED_PIN` | GPIO-Pin für die LEDs |
| `WITCH_SEAT_SENSOR_OVERRIDE` | Software-Sensor für Tests |

Siehe [Handscanner „Stein“](Handscanner-%22Stein%22) und [Seat Sensor](Seat-Sensor) für Hardware-Details.
