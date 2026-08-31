# Übersicht

![Systemarchitektur](assets/architecture.png)

Die Installation nutzt getrennte Komponenten.
Die AI Runtime verbindet diese Komponenten und steuert den Ablauf.

| Komponente | Aufgabe | Schnittstelle | Dokumentation |
|---|---|---|---|
| Image Processing | Verarbeitet Kamera, Handtracking, Seat-Sensor und LEDs. | Sendet WebSocket-Events und Bilddaten an die AI Runtime. | [Handtracking](Handtracking), [Seat Sensor](Seat-Sensor), [Handscanner „Stein“](Handscanner-%22Stein%22) |
| AI Runtime | Steuert State Machine, Handanalyse, LLM, TTS und Audio. | Nutzt WebSocket für Image Processing, Unreal und Debug UI. Nutzt HTTP für LLM und TTS. | [AI Runtime](AI-Runtime), [State Machine](State-Machine), [Handanalyse](Hand-Analyse), [WebSockets](WebSockets) |
| LLM & TTS | Erstellt den Deutungstext und den Audio-Stream. | Stellt HTTP-Services für die AI Runtime bereit. | [LLM & TTS](LLM-&-TTS) |
| Unreal | Zeigt die Hexe, Animationen und Übergänge. | Empfängt WebSocket-Events von der AI Runtime. | [3D / Unreal](3D-Unreal) |
| Debug UI | Zeigt States, Events und Bilddaten. Es kann Sensor-Events simulieren. | Nutzt REST und WebSocket mit der AI Runtime. | [Debug UI](Debug-UI) |
| Betrieb | Startet und verteilt die Services. | Nutzt `.env`, Netzwerk und Virtual Cable. | [Witch Compose](Witch-Compose), [Deployment](Deployment) |

## Ablauf

1. Image Processing sendet Personen- oder Hand-Events an die AI Runtime.
2. Die State Machine wählt die nächste Szene.
3. Die Runtime sendet den Szenenbefehl an Unreal.
4. Die Runtime sendet den Prompt an LLM und TTS.
5. Unreal spielt Animationen. TTS gibt Audio aus.
6. Die Runtime startet die nächste Szene.
