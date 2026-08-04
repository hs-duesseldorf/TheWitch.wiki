## 1. Verwendung des Debug UI

Das Debug UI bietet eine kompakte Übersicht über alle relevanten Faktoren im Gesamtsystem während des Ablaufs. Es unterstützt dabei, Fehler schnell zu identifizieren und zu beheben.

### Bestandteile
- **Kamerafeed**: Live‑Ansicht der aufgenommenen Hand
- **State‑Machine‑Flowchart**: Visualisierung des aktuellen Ablaufs
- **Sensor‑Events**: erkannte Hand‑ und Personenereignisse
- **Aktuelle Szene**: Anzeige des momentanen Systemzustands
- **Reset‑Funktion**: Rückkehr zur ersten Szene
- **Wechsel zum manuellen Debug UI**: Öffnet das manuell steuerbare Interface

<br><br>

## 2. Code‑Bestandteile

Das Debug UI besteht aus einer HTML‑Oberfläche und einer FASTAPI‑basierten Python‑Schnittstelle.  
Die folgenden Dateien sind für das Debug UI relevant:

| Datei | Beschreibung |
|-------|--------------|
| `ArtificialIntelligence/ui/debug_ui.py` | Python‑Schnittstelle auf Basis von FASTAPI. Stellt die Verbindung zwischen State Machine, der runtime und dem Debug UI her. |
| `ArtificialIntelligence/assets/debug_ui.html` | Haupt‑UI für die Live‑Visualisierung des Ablaufs (Kamerafeed, StateMachine‑Flowchart, Szenenstatus, Sensor‑Events). |
| `ArtificialIntelligence/assets/debug_ui_manual.html` | Manuelles Debug‑Interface zur direkten Steuerung einzelner Schritte ohne automatischen Ablauf. |

### Kurzinfo State Machine
Die State Machine steuert den logischen Ablauf des Systems. Sie definiert, welche Phase als Nächstes erreicht wird und reagiert auf erkannte oder simulierte Ereignisse. Damit bildet sie den zentralen Entscheidungsmechanismus, der den Übergang zwischen Idle, Willkommen, Handscan, Handanalyse und Outro koordiniert.

### Kurzinfo Runtime
Die Runtime verbindet alle technischen Komponenten miteinander. Sie übernimmt die Kommunikation zwischen Sensoren, State Machine, Unreal Engine, Server, LLM und TTS. Gleichzeitig verwaltet sie den aktuellen Zustand und stellt Funktionen bereit, um Ereignisse auszulösen oder zu simulieren.

<br><br>

---

<br><br>

## 3.1 debug_ui.py

Die Datei `debug_ui.py` stellt die serverseitige API‑Schicht des Debug UI bereit. Das Skript liefert Statusinformationen, stellt den State‑Machine‑Graphen bereit und ermöglicht das Auslösen sowie Simulieren von Ereignissen.

### Sicherheitshinweis
Die API ist vollständig offen konfiguriert (`allow_origins=["*"]`) und ist ausschließlich für Debug‑Zwecke vorgesehen!

### Eingehende Elemente
- **Runtime‑Objekt**: aktueller Zustand, Event‑Trigger, Simulationen
- **StateMachine-Objekt**: Graph, verfügbare Trigger
- **Umgebungsvariablen**: Ports für UI und WebSockets [.env]

### Ausgehende Befehle an Runtime / State Machine

| Endpoint | Beschreibung |
|---------|--------------|
| `POST /api/reset` | Setzt die State Machine zurück (default erste Szene) |
| `POST /api/trigger/{event}` | Löst ein definiertes State‑Event aus (Achtung, richtige Schreibweise!) mit Übergang gemäß der State Machine |
| `POST /api/state/{state}` | Erzwingt einen bestimmten State und überschreibt momentanen Zustand |
| `POST /api/sim_hand_event/{event}` | Simuliert ein Hand‑Event, erstellt ein "echtes" Event |
| `POST /api/sim_person_event/{event}` | Simuliert ein Personen‑Event, erstellt ein "echtes" Event |
| `POST /api/sim_animation_event` | Simuliert Bestätigung eines abgeschlossenen Animationsevents |

Weiteres zu den Simulierungen kommt in 3.3

### Ausgehende Informationen (Status / Daten)
- Bereitstellung der HTML‑Oberflächen: `debug_ui.html`, `debug_ui_manual.html`
- Aktueller State: `/api/state`
- State‑Machine‑Graph: `/api/state-machine-graph`
- WebSocket‑Konfiguration: `/api/config`
- Szenen‑Informationen: `/api/state_info`

### Visualisierung Ablauf

```mermaid
flowchart LR

    A["Sensoren\n(Hand, Person)"] --> B["WebSocket Streams"]
    B --> C["Runtime\n(Kommunikation & Steuerung)"]
    C --> D["State Machine\n(Szenenlogik)"]
    D --> E["debug_ui.py\n(API Layer)"]
    E --> F["debug_ui.html\n(Visualisierung)"]
```

<br><br>

## 3.2. debug_ui.html

Die Datei `debug_ui.html` bildet die clientseitige Oberfläche des Debug UI. Sie stellt die visuelle Darstellung des Systemablaufs bereit und verbindet die HTML‑Struktur mit den Live‑Datenströmen aus Kamera, Sensoren und State Machine.

<p align="center">
   <img style="max-width: 1200px;" src="https://github.com/user-attachments/assets/3dabd46f-65ba-4b27-b67c-c6a5c039b3aa" />
</p>

### Eingehende Informationen
- **WebSocket‑Streams**
  - Kamerastream (JPEG‑Frames)
  - ROI‑Stream (Region‑of‑Interest‑Frames)
  - Sensor‑Events (Hand‑Erkennung, Personen‑Erkennung)
  - State‑Machine‑Events (Statusänderungen, Übergänge)

- **REST‑API‑Abfragen**
  - `/api/config` – liefert WebSocket‑Port für die Streams
  - `/api/state` – liefert den aktuellen State‑Machine‑Zustand
  - `/api/state-machine-graph` – liefert die Mermaid‑Graphdefinition zur Darstellung des Ablaufs

### Ausgehende Informationen
- **Befehle an die State Machine**
  - `/api/reset` – setzt die State Machine auf die erste Szene zurück  
    (wird durch den Reset‑Button ausgelöst)

### Funktionsweise im Überblick
`debug_ui.html` verbindet die visuelle Oberfläche mit den Live‑Daten des Systems. Es öffnet WebSocket‑Verbindungen, empfängt Bild‑ und Eventdaten und aktualisiert die Darstellung fortlaufend.

- Darstellung der Kamerastreams
- Anzeige erkannter Events im JSON‑Format
- Aktualisierung des aktuellen State‑Machine‑Zustands
- Rendering und Aktualisierung des State‑Machine‑Flowcharts
- Wechsel zum manuellen Debug UI (`debug_ui_manual.html`)

<br><br>

## 3.3 debug_ui_manual.html

Die Datei `debug_ui_manual.html` stellt eine manuelle Debug‑Oberfläche bereit, mit der sich der Ablauf der State Machine gezielt simulieren lässt. Im Gegensatz zum regulären Debug UI, das Live‑Daten aus Sensoren und der Unreal‑Engine anzeigt, ermöglicht dieses Interface das aktive Auslösen von Ereignissen ohne echte Hardware oder erkannte Eingaben. Dadurch können Szenenübergänge, Fehlerfälle und Sonderzustände reproduziert und getestet werden.

<p align="center">
   <img style="max-width: 1200px;" src="https://github.com/user-attachments/assets/4031c4ca-42db-444f-8069-e4a5d3ee3e19" />
</p>

### Möglichkeiten
Die Simulation im debug_ui_manual.html ermöglicht es, typische Fehlerfälle gezielt auszulösen und Szenenübergänge präzise zu testen, da vorherige Szene, gültige Trigger und aktueller Zustand direkt sichtbar sind. Gleichzeitig lässt sich der gesamte Ablauf ohne Kamera, Person oder Unreal‑Animationen durchspielen. Damit die Simulation vollständig isoliert bleibt, deaktiviert das Manual‑Debug‑UI bestimmte WebSocket‑Broadcasts, sodass keine Live‑Daten mehr einfließen und reale Sensor‑Events den Test nicht beeinflussen.

### Manual‑Debug‑WebSocket‑Stream
Das Manual‑Debug‑UI öffnet eine eigene WebSocket‑Verbindung `/ws/manual-debug`
Sobald mindestens eine Instanz dieser Seite geöffnet ist, aktiviert die Runtime einen **eingeschränkten Broadcast‑Modus**, in welchem definierte Broadcast‑Gruppen werden deaktiviert werden:

runtime.py
```python
self.disabled_broadcasts_on_manual_debug_ui = {"camera", "unreal", "events"}
```

Hier kann man theoretisch auswählen, welche Broadcast-Gruppen man aktiviert lassen möchte. Somit könnte man z.B. alles simulieren außer die Verbindung zu Unreal, welche Live behandelt wird. Das System ist jedoch noch nicht getestet.

### Button‑Struktur
Die Oberfläche stellt Buttons bereit, die jeweils ein bestimmtes Ereignis simulieren.  
Jeder Button besitzt ein `data-*`‑Attribut, das den auszulösenden Eventtyp definiert:

- `data-hand-event="..."`  
- `data-person-event="..."`  
- `data-animation-event="..."`

Beim Klick wird automatisch der passende API‑Call ausgeführt und der neue Zustand angezeigt.

### Simulationsbefehle

| Kategorie | Button‑Event | API‑Call | Bedeutung |
|----------|--------------|----------|-----------|
| **Hand‑Events** | `hand_detected` | `/api/sim_hand_event/hand_detected` | Hand wurde erkannt |
| | `hand_absent` | `/api/sim_hand_event/hand_absent` | Keine Hand im Sichtfeld |
| | `hand_wrong_side` | `/api/sim_hand_event/hand_wrong_side` | Falsche Hand wurde eingelegt |
| | `hand_not_fully_in_view` | `/api/sim_hand_event/hand_not_fully_in_view` | Hand ist teilweise außerhalb des Frames |
| | `hand_tilted` | `/api/sim_hand_event/hand_tilted` | Hand ist schräg oder verdreht |
| **Person‑Events** | `person_absent` | `/api/sim_person_event/person_absent` | Keine Person erkannt |
| | `person_detected` | `/api/sim_person_event/person_detected` | Person innerhalb eines Radius erkannt |
| | `person_seated` | `/api/sim_person_event/person_seated` | Person ist sehr nah |
| **Animation‑Events** | `animation-event_done` | `/api/sim_animation_event` | Unreal‑Animation wurde abgeschlossen |

<br><br>

---

<br><br>

## 4. Verbindungsaufbau

Die korrekten Pfade zum aufrufen der HTML lauten:

- **Haupt‑Debug‑UI:**  
  `http://<IP>:<WITCH_AI_UI_PORT>/`
  `http://<IP>:<WITCH_AI_UI_PORT>/debug_ui.html`

- **Manuelles Debug‑UI:**  
  `http://<IP>:<WITCH_AI_UI_PORT>/debug_ui_manual.html`

### [IP]
Die benötigte IP‑Adresse des Systems kann unter Windows über den Befehl `ipconfig` im Terminal (CMD oder PowerShell) ausgelesen werden. Relevant ist die **IPv4‑Adresse** des aktiven Netzwerkadapters.

### [WITCH_AI_UI_PORT]
Der verwendete Port wird in der `.env`‑Datei festgelegt und muss im Browser zusammen mit der IP‑Adresse angegeben werden.

<br><br>

## 5. Erweiterungsschritte

Zukünftige Erweiterungen des Debug‑UI oder der Simulation folgen einem klaren Ablauf:

1. **Neuen Event‑Typ definieren**  
   - in der Runtime eine passende Methode zur Event Behandlung ergänzen  
   - zum simulieren API‑Endpoint in `debug_ui.py` hinzufügen

2. **Button im HTML anlegen**  
   - neues `data-*`‑Attribut vergeben oder vorhandenes erweitern
   - neuen Query-Selector im <script> ergänzen.

3. **State Machine erweitern**  
   - neuen Trigger oder neuen Übergang definieren  
   - sicherstellen, dass `get_available_triggers_for_scene()` den neuen Trigger ausgibt

4. **Optional: Broadcast‑Verhalten anpassen**  
   - neue Broadcast‑Gruppe in `runtime.broadcast_groups` definieren  
   - Gruppe in `disabled_broadcasts_on_manual_debug_ui` ggbf. hinzufügen

