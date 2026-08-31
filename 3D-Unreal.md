# 3D / Unreal

Unreal zeigt die Hexe, Animationen und Übergänge.
Die AI Runtime steuert den Ablauf.
Unreal verarbeitet die Befehle der Runtime.

![Unreal-Viewport](assets/unreal-viewport.png)

## Verbindung

`TheWitchClient` erstellt diesen WebSocket:

```text
ws://127.0.0.1:8081/ws/ai-3d
```

Bei einem Remote-System muss die Blueprint-Konstante die IP-Adresse der AI Runtime enthalten.

## Events

Die Eventtypen stehen in `TheWitch/shared/events.py`.

| Richtung | Event | Daten |
|---|---|---|
| AI → Unreal | `scene_command` | `scene`, `animation`, `effects`, `text` |
| AI → Unreal | `analysis_started` | `scene` |
| AI → Unreal | `analysis_result` | `scene`, `text` |
| AI → Unreal | `error` | `message` |
| Unreal → AI | `event_done` | `type` |

## WebSocket-Plugin

`3D/Plugins/BlueprintWebsockets` stellt WebSocket-Funktionen für Blueprints bereit.
`UWebSocket` stellt diese Funktionen bereit:

- `Connect()`
- `Close()`
- `IsConnected()`
- `SendMessage()` für JSON-Text
- `SendBinaryMessage()` für Binärdaten

Das Plugin stellt auch Events für Verbindung, Fehler, Ende der Verbindung, Text und Binärdaten bereit.

![Unreal-Event-Graph](assets/unreal-event-graph.png)

## Dateien

| Pfad | Inhalt |
|---|---|
| `3D/Content/Blueprints/` | Client- und Darstellungslogik |
| `3D/Content/Events/` | Blueprint-Events |
| `3D/Content/MetaHumans/Witch/` | MetaHuman und Animation Blueprints |
| `3D/Content/TransitionLevelSequence.uasset` | Übergang |
| `3D/Content/Audio/Music/` | Musik und Szenen-Audio |
| `3D/Content/Meshes/SM_HalfSphereBackground.uasset` | HDRI-Hintergrund |

## Blueprint-Events

`TheWitchClient` empfängt eine WebSocket-Nachricht.
Er liest das Feld `type` mit `JsonBlueprintUtilities`.
`TypeMap` ordnet den Typ einer Blueprint-Klasse zu.

| Blueprint | Daten |
|---|---|
| `BP_SceneCommandEvent` | `scene`, `animation` |
| `BP_AnalysisStartedEvent` | `scene` |
| `BP_AnalysisResultEvent` | `text` |
| `BP_ErrorEvent` | `message` |
| `BP_WitchResponseEvent` | Antwort von Unreal an die Runtime |

Diese Custom Events verarbeiten die eingehenden Objekte:

- `OnSceneCommandEvent`
- `OnAnalysisStartedEvent`
- `OnAnalysisResultEvent`

`SendResponse` serialisiert `BP_WitchResponseEvent` als JSON.
Danach sendet `SendResponse` die Nachricht über den WebSocket.

## `TheWitchClient`

`TheWitchClient` verbindet die AI Runtime mit Unreal.
Das Level setzt diese Referenzen:

| Referenz | Zweck |
|---|---|
| `WitchRef` | Referenz auf den `BP_Witch`-Actor. |
| `LookAtActor` | Actor für die Blickrichtung der Hexe. |
| `IntroLoopAudio` | Audio-Komponente für die Intro-Musik. |
| `TransitionLoopAudio` | Audio-Komponente für die Übergangsmusik. |
| `EventAudio` | Audio-Komponente für Szenen-Audio. |

Bei `BeginPlay` führt `TheWitchClient` diese Schritte aus:

1. Er setzt die Intro- und Transition-Musik.
2. Er lädt `lipsyncPreset`.
3. Er setzt `LookAtTarget` in `Face_AnimBP` auf `LookAtActor`.
4. Er erstellt einen `LevelSequencePlayer` für `TransitionLevelSequence`.
5. Er erstellt den WebSocket und bindet `OnWebSocketMessageReceived`.
6. Er verbindet den WebSocket mit `/ws/ai-3d`.

`OnSceneCommandEvent` steuert Musik und Animation.
`sceneAnimChoose` ordnet einer Szene ein `AnimMontage`-Asset zu.
Die Map enthält diese Animations-Montagen:

| Szene | Montage |
|---|---|
| `scene_debug_shot_5_hand_pulled_away` | `HandAbsent` |
| `scene_debug_shot_2_hand_tilted` | `HandTilted` |
| `scene_debug_shot_3_hand_wrong_side` | `HandWrongSide` |
| `scene_5_handscan` | `Handscan` |
| `scene_9_outro` | `Outro` |

`TheWitchClient` spielt die Animations-Montage auf `WitchRef`.
Nach dem Ende der Animations-Montage ruft er `SendResponse` auf.
Auch Analysebeginn und Analyseergebnis rufen `SendResponse` auf.

## Transition und Audio

`TransitionLevelSequence.uasset` liegt in `3D/Content/`.
`TheWitchClient` erstellt den `LevelSequencePlayer` bei `BeginPlay`.
Die Analyse spielt die Sequence vorwärts.
Das Outro spielt die Sequence rückwärts.

Diese Musikassets liegen in `3D/Content/Audio/Music/`:

| Asset | Audio-Komponente |
|---|---|
| `ThewitchIntro.uasset` | `IntroLoopAudio` |
| `Thewitch_Transition.uasset` | `TransitionLoopAudio` |
| `Intro_Sounds.uasset` | `EventAudio` |

`OnSceneCommandEvent` nutzt `SetSound`, `Play` und `FadeOut`.
Das Level setzt die drei Audio-Komponenten im `TheWitchClient`.

## `BP_Witch`

`BP_Witch` ist der MetaHuman-Actor.
Er verarbeitet keine WebSocket-Nachrichten.

Der Actor enthält diese Komponenten:

- Body-Skeletal-Mesh
- Face-Skeletal-Mesh
- Groom-Komponenten
- Cloth-Komponenten
- MetaHuman-Komponente
- LODSync-Komponente

Diese Variablen steuern Live Link:

- `LiveLinkSubject`
- `UseLiveLink`
- `UseARKit`

`LiveLinkSetup` startet nach der Initialisierung von Body oder Face.
Die Methode setzt Live-Link-Subject und Retarget-Asset.
Für Face setzt die Methode auch das Live-Link-Subject für das Gesicht in `Face_AnimBP`.

Das Construction Script verarbeitet die untergeordneten Skeletal-Mesh-Komponenten.
Es setzt die Leader-Pose-Verbindung, die Animationsklasse und die Editor-Animation.

`TheWitchClient` spielt Animations-Montagen für den Körper auf `WitchRef`.
Er setzt das Blickrichtungsziel in `Face_AnimBP`.
`Face_AnimBP` steuert Blickrichtung, Blinzeln und Sakkaden.
Live Link liefert Gesichtsdaten für Lip-Sync.

Die Animations-Montagen für den Körper liegen in `3D/Content/Relax_Seating_Conversation_Anim_Set/Animations/`.

## Level

`Main.umap` enthält die Actors und Referenzen.
Setze im Details-Panel von `TheWitchClient` mindestens `WitchRef`, `LookAtActor` und die drei Audio-Komponenten.
`TheWitchClient` erstellt den Sequence Player zur Laufzeit.
Das Level braucht dafür keinen Sequence-Actor.

## Plattform

Das Projekt nutzt Unreal Engine 5.7.
