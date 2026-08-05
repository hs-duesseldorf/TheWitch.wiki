## 1. Was ist eine State Machine?

Eine State Machine ist ein Modell, das den Ablauf eines Systems anhand klar definierter Zustände und Übergänge strukturiert. Zu jedem Zeitpunkt befindet sich das System in genau einem Zustand. Ereignisse (Trigger) bestimmen, ob ein Übergang in einen anderen Zustand stattfinden darf. Dadurch wird der Ablauf nachvollziehbar, reproduzierbar und eindeutig definiert.

State Machines werden eingesetzt, um komplexe Abläufe zu ordnen, Fehlerzustände kontrolliert zu behandeln und sicherzustellen, dass nur gültige Übergänge ausgeführt werden. Sie eignen sich besonders für Systeme, die auf externe Signale reagieren und deren Verhalten klar definiert sein muss.

### Bestandsteile

- Hauptszenen: Idle → Welcome → Seated → Intro → Awaiting Hand → Handscan → Hand Detected → Handscan Done → Analysis → Outro
- Debug‑Szenen für Fehler bei der Handerkennung
- Person‑Trigger (`person_detected`, `person_seated`, `person_absent`)
- Hand‑Trigger (`hand_detected`, `hand_absent`, `hand_wrong_side`, `hand_not_full_in_view`, `hand_tilted`)
- Vollständige Transition‑Liste für alle gültigen Zustandswechsel
- Handler‑Logik zur Verarbeitung von Triggern und Szenenwechseln
- GraphMachine‑Integration zur Visualisierung der State Machine (Mermaid)

### Übersichtsdiagramm

Das folgende Diagramm zeigt eine vereinfachte Darstellung der tatsächlichen State Machine und ist unter Umständen nicht ganz korrekt. Es dient zum allgemeinen Verständnis.

```mermaid
stateDiagram-v2
    [*] --> scene_0_idle

    scene_0_idle --> scene_1_welcome: person_detected
    scene_1_welcome --> scene_2_seated: person_seated

    scene_2_seated --> scene_3_intro: auto_trigger
    scene_3_intro --> scene_4_awaiting_hand: auto_trigger

    scene_4_awaiting_hand --> scene_5_handscan: hand_detected
    scene_5_handscan --> scene_6_hand_detected: auto_trigger
    scene_6_hand_detected --> scene_7_handscan_done: hand_detected

    scene_7_handscan_done --> scene_8_analysis: auto_trigger
    scene_8_analysis --> scene_9_outro: auto_trigger

    scene_9_outro --> scene_0_idle: person_absent

    %% Debug States
    scene_4_awaiting_hand --> debug_state: hand_error
```

### Handler‑Funktionen

Die folgenden Funktionen steuern den Ablauf der State Machine und definieren, wie Trigger verarbeitet werden.

| Funktion                         | Beschreibung |
|----------------------------------|--------------|
| `trigger(trigger)`   | Führt einen Trigger aus und löst ggf. einen Szenenwechsel aus. |
| `advance(trigger)`   | Kernlogik für Zustandswechsel basierend auf Triggern. |
| `event_done(scene)`  | Löst Auto‑Trigger aus, wenn eine Szene abgeschlossen ist. |
| `force_state(state)`        | Setzt den Zustand direkt (Debug‑Funktion). |
| `reset()`                        | Setzt die State Machine auf den Idle‑Zustand zurück. |
| `get_available_triggers_for_scene(scene)` | Liefert alle gültigen Trigger für eine Szene. |

### GraphMachine‑Integration

Die State Machine nutzt einen internen GraphMachine‑Wrapper. Die GraphMachine selbst führt keine Logik aus, sondern stellt die Struktur bereit. Die tatsächliche Logik liegt vollständig in den Handler‑Funktionen. Die Funktionen lassen sich zusammenfassen mit:

- bildet die Struktur der State Machine ab
- registriert alle Szenen und Transitions 
- ermöglicht die Visualisierung (Mermaid‑Diagramme) 
- erlaubt Debug‑Tools, den aktuellen Zustand auszulesen

<br></br>

## 2. Integration mit `events.py` und `runtime.py`

### `events.py`

`shared/events.py` definiert unter anderem alle Ereignisse, die die State Machine auslösen können. Diese sind Projektweit definiert, um einen uniformen Umgang zu gewährleisten. Relevanz zur State Machine hat hier:

- `HandEvent` (Handtracking‑Trigger)
- `PersonEvent` (Personenerkennung)
- `EventDoneEvent` (Abschluss einer Szene)
- Analyse‑bezogene Events (`AnalysisStartedEvent`, `AnalysisResultEvent`)

### `runtime.py`

`runtime.py` verbindet externe Ereignisse mit der State Machine, reagiert auf äußere Signale und steuert den Ablauf:

- Weiterleitung von Sensor‑Triggern (Hand, Person)
- Synchronisation zwischen Animationen, Effekten und Szenen
- Bereitstellung der aktuellen Szene für andere Systemkomponenten

---

<br></br>

## 3. Szenen

Die State Machine besteht aus einer Reihe definierter Szenen, die den Ablauf strukturieren. Jede Szene repräsentiert einen klar abgegrenzten Zustand des Systems. Die Szenen lassen sich in Gruppen abstrahieren, welche die unterschiedlichen Phasen des Ablaufs abbilden. Genaue Szenenbeschreibungen und die aktuellen definierten Szenen findet man im Code in `shared/events.py` und `ArtificialIntelligence/state_machine.py`

### Szenengruppen

- **Initialszenen**  
  - `scene_0_idle`  
  - `scene_1_welcome`

- **Introszenen**  
  - `scene_2_seated`  
  - `scene_3_intro`

- **Handscan‑Szenen**  
  - `scene_4_awaiting_hand`  
  - `scene_5_handscan`  
  - `scene_6_hand_detected`  
  - `scene_7_handscan_done`

- **Analyse‑Szene**  
  - `scene_8_analysis`

- **Outro‑Szene**  
  - `scene_9_outro`

- **Debug‑Szenen** 

### Debug‑Szenen

Diese Szenen werden durch Handtracking‑Fehler ausgelöst und dienen der Fehlerbehandlung.

| Debug‑Szene                         | Bedeutung |
|-------------------------------------|-----------|
| `scene_debug_shot_2_hand_tilted`    | Die Hand ist gekippt und kann nicht korrekt gescannt werden |
| `scene_debug_shot_3_hand_wrong_side`| Die falsche Handseite (Handrücken) wurde erkannt |
| `scene_debug_shot_4_hand_not_fully_in_view` | Die Hand ist nicht vollständig im Sichtfeld der Kamera |
| `scene_debug_shot_5_hand_pulled_away` | Die Hand wurde zu früh entfernt |
| `scene_debug_gaslight`              | Die Witch bittet um die andere Hand, egal welche vorliegt |

### Szenenattribute

Jede Szene besitzt zusätzliche Attribute, die das Verhalten der State Machine steuern. Diese Attribute ermöglichen eine feinere Steuerung des Ablaufs und definieren, wie die State Machine auf interne und externe Ereignisse reagiert.

| Attribut        | Beschreibung | Verwendung |
|-----------------|--------------|------------|
| `auto_trigger`  | Wird nach Abschluss einer Szene automatisch ausgeführt, löst einen Übergang aus | `scene_2_seated`, `scene_3_intro`, `scene_5_handscan`, `scene_7_handscan_done`, `scene_8_analysis` |
| `is_analysis`   | Markiert Szenen, die zur Analyse gehören, erleichtert Zuordnung | `scene_8_analysis` |
| `hand_locked`   | Verhindert störende Handerkennungen in Szenen, welche dies nicht mehr brauchen | `scene_5_handscan` |

<br></br>

## 4.1 Transitions

Transitions definieren die gültigen Übergänge zwischen Szenen. Sie legen fest, welcher Trigger in welchem Zustand zu welchem Folgezustand führt. Die State Machine nutzt diese Regeln, um externe und interne Ereignisse korrekt zu verarbeiten.

### Aufbau einer Transition

| Feld      | Bedeutung |
|-----------|-----------|
| *trigger* | Das Ereignis, das den Übergang auslöst. |
| *source*  | Der aktuelle Zustand, in dem der Trigger gültig ist. |
| *dest*    | Der Zielzustand, in den gewechselt wird. |

```Code
Transition(
   trigger='hand_detected', 
   source='scene_4_awaiting_hand', 
   dest='scene_5_handscan'
)
```

<br></br>

## 4.2 Trigger

Trigger stammen aus zwei Quellen, Externen Triggern (Ereignisse aus `events.py`, z. B. HandEvent oder PersonEvent) und Internen Triggern (Szenenattribut `auto_trigger`). Die State Machine verarbeitet Trigger über die Funktion:

```code
advance(trigger: str | None)
```

### Ablauf

1. aktueller Zustand wird ermittelt (*source*)
2. Prüfung, ob eine Transition mit *source*, *trigger* existiert
3. wenn ja → Zustand wird auf *dest* gesetzt
4. wenn nein → Zustand bleibt unverändert

### Beispieldiagramm

```mermaid
stateDiagram-v2

    %% Haupt-Transitions
    scene_4_awaiting_hand --> scene_5_handscan: hand_detected
    scene_5_handscan --> scene_6_hand_detected: scene_5_handscan_done
    scene_6_hand_detected --> scene_7_handscan_done: hand_detected

    %% Debug-Transitions
    scene_4_awaiting_hand --> scene_debug_shot_2_hand_tilted: hand_tilted
    scene_5_handscan --> scene_debug_shot_5_hand_pulled_away: hand_absent
```

---

### Person‑Trigger

- Ausgelöst durch: `PersonEvent`
- Relevanz am Anfang und Ende Eines Durchlaufs

| Trigger             | Bedeutung |
|---------------------|-----------|
| *person_detected*   | Eine Person wurde im Erfassungsbereich erkannt |
| *person_seated*     | Die Person nah genug im vorgesehenen Bereich |
| *person_absent*     | Die Person hat den Bereich verlassen; Rückkehr zu Idle |

---

### Hand‑Trigger

- Ausgelöst durch: `HandEvent`
- Relevanz im gesamten Handscan‑Ablauf und den Debug‑Szenen

| Trigger                     | Bedeutung |
|-----------------------------|-----------|
| *hand_detected*             | Eine Hand wurde erkannt |
| *hand_absent*               | Die Hand ist nicht mehr sichtbar |
| *hand_wrong_side*           | Die falsche Handseite (Handrücken) wird gezeigt |
| *hand_not_fully_in_view*    | Die Hand ist nicht vollständig im Sichtfeld |
| *hand_tilted*               | Die Hand ist gekippt und kann nicht korrekt gescannt werden |
| *gaslight_reject*           | Signalisiert, dass die andere Hand vorgezeigt werden soll |

---

### Auto‑Trigger

Interne Trigger werden nicht durch Sensoren ausgelöst, sondern sind Szenenattribute, welche nach Ablauf einer Szene durch `event_done(scene)` aktiviert werden. Diese Trigger sind namentlich erkennbar, da sie mit _done enden. Beispiel: `scene_2_seated_done`, `scene_3_intro_done`.

---

### Analyse‑Trigger

- Ausgelöst durch: `AnalysisStartedEvent`, `AnalysisResultEvent´  
- Relevanz in der Analyse Szene, signalisieren den Start und Ende des Analysevortrags der Witch

| Trigger                 | Bedeutung |
|-------------------------|-----------|
| *analysis_started*      | Die Analyse wurde gestartet |
| *analysis_result_ready* | Die Analyseergebnisse liegen vor |
