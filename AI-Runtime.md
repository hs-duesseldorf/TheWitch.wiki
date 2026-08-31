# AI Runtime

Die Runtime steuert den Ablauf der Installation.
Sie verbindet Image Processing, State Machine, LLM, TTS, Unreal und Debug UI.

Die Hauptdatei ist `TheWitch/ArtificialIntelligence/runtime.py`.

## Start

`Runtime()` erstellt diese Objekte:

- `WebSocketServer` auf `WITCH_AI_PORT`
- `StateMachine`
- `HandAnalyzer`
- `ScenePromptBuilder`
- `SpeechPipeline` mit `LLMClient` und `TTSClient`
- `EventChannel` für `/ws/ip-ai` und `/ws/ai-3d`

`run()` startet das Debug UI in einem Daemon-Thread.
Danach startet `run()` den WebSocket-Server.

## WebSocket-Routen

| Route | Eingabe | Aktion |
|---|---|---|
| `/ws/ip-ai` | `HandEvent`, `PersonEvent` | Die Runtime prüft und verarbeitet das Event. |
| `/ws/ip-ai-video` | Kamera-Frames | Die Runtime sendet die Frames an `/ws/ai-3d-video`. |
| `/ws/ip-roi` | ROI-Frames | Die Runtime sendet die Frames an `/ws/ai-3d-roi`. |
| `/ws/ai-3d` | `EventDoneEvent` | Die Runtime verarbeitet die Unreal-Bestätigung. |
| `/ws/ai-3d-video` | – | Ziel für Kamera-Frames. |
| `/ws/ai-3d-roi` | – | Ziel für ROI-Frames. |

`EventChannel.decode()` liest eine JSON-Nachricht.
`msgspec` erstellt daraus ein `WitchEvent` aus `shared/events.py`.
Die Runtime verwirft ungültige Nachrichten.

## Sensor-Events

`handle_image_processing_event()` trennt Hand- und Personen-Events.

- Die Runtime verarbeitet Hand-Events nur in `scene_4_awaiting_hand`, `scene_5_handscan` und `scene_6_hand_detected`.
- In `scene_4_awaiting_hand` speichert die Runtime ein gültiges `HandEvent` in `_accepted_hand_event`.
- Ein Personen-Event setzt die Handwahl zurück. Das gilt nicht für `person_absent`.
- Die Runtime sendet den Trigger an `StateMachine.trigger()`.
- Bei einer Transition ruft die Runtime `apply_state_change()` auf.

Bei einer Debug-Szene speichert die Runtime den Rückkehr-State.
Nach der Rückkehr wartet sie `WITCH_DEBUG_COOLDOWN_SECONDS`.

## Szenen

`state_handlers` ordnet einer Szene eine Methode zu.

![State-Machine-Graph](assets/ai-runtime-state-machine.png)

- Welcome, Seated, Intro, Handscan, Handscan Done, Outro und Debug-Szenen rufen `speak_scene()` auf.
- Handscan sendet einmal `AnalysisStartedEvent` an Unreal.
- Analyse erstellt einen Prompt mit `HandAnalyzer.build_prompt(_accepted_hand_event)`.
- Ohne Analyse-Ergebnis nutzt die Runtime den Szenen-Prompt.
- Die Analyse-Audioausgabe nutzt `PitchShift(-4)`.
- Idle setzt den Zyklus-State zurück.

## Sprache und Szenenwechsel

`start_speech()` startet nur einen Speech-Task.
Bei einem aktiven Task speichert die Runtime die neue Anfrage in `queued_speech`.

`run_speech()` führt diese Schritte aus:

1. Die Runtime erzeugt Text mit `SpeechPipeline.generate_text()`.
2. Die Runtime bereinigt den Text mit `normalize_llm_text()`.
3. Die Runtime sendet `SceneCommandEvent` an Unreal.
4. In der Analyse sendet die Runtime zusätzlich `AnalysisResultEvent`.
5. `SpeechPipeline.play_text()` gibt den Audio-Stream aus.
6. `advance_scene_after_speech()` startet den nächsten State.

Bei einem Fehler sendet die Runtime `ErrorEvent` an Unreal.
Sie wartet zwei Sekunden und versucht dieselbe Szene erneut.

## Unreal-Bestätigung

Die Runtime kann auf eine Unreal-Bestätigung warten.
Setze dazu `WITCH_WAIT_FOR_UNREAL_ACK=true`.

Nach `SceneCommandEvent`, `AnalysisStartedEvent` oder `AnalysisResultEvent` speichert die Runtime einen `PendingUnrealAck`.
Unreal sendet danach `EventDoneEvent`.
Die Runtime ruft dann `StateMachine.event_done()` auf.

Ohne diese Option startet die Runtime den nächsten State nach der Audioausgabe.

## Manuelle Steuerung

Das Debug UI nutzt diese Methoden:

- `simulate_hand_event()`
- `simulate_person_event()`
- `acknowledge_unreal_event()`
- `force_state()`

Die Simulationsmethoden setzen `origin` auf `ManualSimulation`.
