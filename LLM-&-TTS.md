# LLM & TTS

## Übersicht

Das Projekt verwendet ein **Large Language Model (LLM)** und ein **Text-to-Speech-System (TTS)**, um die Aussagen der Wahrsagerin dynamisch zu erzeugen und anschließend als Sprache auszugeben.

Beide Modelle laufen auf dem HSD-Server.

Dabei übernimmt das LLM die Generierung und sprachliche Umformulierung des Textes. Das TTS-System wandelt den daraus entstandenen Text anschließend in Audio um. Der `AudioPlayer` übernimmt die weitere Verarbeitung des Audios und dessen Ausgabe an die konfigurierten Audiogeräte.

Die wichtigsten Komponenten befinden sich in folgenden Dateien:

* `scene_prompt_builder.py`

  * Erstellt den System Prompt und den Scene Prompt für das LLM.
  * Verwaltet die Basissätze der Szenen.
  * Implementiert das Shuffle-Bag-System.
  * Fügt szenenspezifische Regeln und Beispiele hinzu.

* `llm_client.py`

  * Übernimmt die Kommunikation mit dem LLM über Ollama.
  * Unterstützt synchrone, asynchrone und gestreamte Generierung.
  * Übernimmt Fehlerbehandlung und Bereinigung der LLM-Antwort.

* `speech_pipeline.py`

  * Verbindet LLM, TTS und AudioPlayer.
  * Steuert den Ablauf der Sprachgenerierung.
  * Verwaltet den Status der Speech Pipeline.

* `tts_client.py`

  * Übernimmt die Kommunikation mit dem TTS-Server.
  * Wandelt den generierten Text in Audio um.
  * Unterstützt Audio-Streaming.

* `audio_player.py`

  * Verarbeitet das erzeugte Audio.
  * Übernimmt Resampling, Buffering und Wiedergabe.
  * Verwaltet die Audioausgabegeräte und das Virtual Cable.
  * Unterstützt das für Unreal benötigte Speaker Delay.

* `design_voice.py`

  * Erstellt bei Bedarf eine Voice-Reference über das VoiceDesign-Modell.
  * Wird insbesondere verwendet, wenn keine geeignete Beispielaufnahme für Voice Cloning vorhanden ist.

---

# LLM

## Verwendetes Modell

Das verwendete LLM wird über die `.env` Datei festgelegt:

```env
WITCH_OLLAMA_MODEL=hf.co/unsloth/Qwen3-8B-GGUF:Qwen3-8B-Q4_K_M.gguf
```

Das Modell wird serverseitig über **Ollama** ausgeführt.

Der `LLMClient` erhält das konfigurierte Modell und verwendet es für die Generierung der Antworten.

---

# Prompt-Erstellung

Die Erstellung des Prompts erfolgt in:

```text
scene_prompt_builder.py
```

Das LLM erhält einen **System Prompt** und einen **Scene Prompt**.

Der System Prompt enthält die allgemeinen Regeln dafür, wie das LLM seine Antworten formulieren soll. Dazu gehören unter anderem:

* Die Ausgabe erfolgt auf Deutsch.
* Die Sprache soll natürlich und flüssig klingen.
* etc....

Der Scene Prompt ergänzt den System Prompt um die Informationen der aktuell aktiven Szene. Dazu gehört:
* Ein zufällig ausgewählter Basissatz
* Falls vorhanden weitere Beispielsätze
* Szenenspezifische Regeln
* Und die Hauptaufgabe des LLM's, nämlich den Basissatz neu zu formulieren.

---

# Basissätze aus `package.json`

Die inhaltliche Grundlage der Aussagen befindet sich in der `package.json`.

Für jede Szene können dort mehrere Basissätze hinterlegt werden. Diese Basissätze geben vor, welche Information die Wahrsagerin in der jeweiligen Situation vermitteln soll.
Der Basissatz wird anschließend vom LLM sprachlich umformuliert.

Dadurch wird zwischen dem eigentlichen Inhalt und der sprachlichen Gestaltung unterschieden:

* Der Basissatz definiert den Inhalt.
* Das LLM übernimmt die natürliche Formulierung.
* Das TTS übernimmt anschließend die Sprachsynthese.

Die Basissätze werden beim Aufbau des Scene Prompts aus der jeweiligen Szene geladen.

---

# Shuffle Bag System

Damit sich die Aussagen bei wiederholten Durchläufen nicht immer gleich anhören, wird für die Auswahl der Basissätze ein **Shuffle-Bag-System** verwendet.

Der Shuffle Bag sorgt dafür, dass:

* die verfügbaren Basissätze einer Szene zunächst alle verwendet werden,
* erst danach ein neuer Durchlauf des Bags beginnt,
* ein gerade verwendeter Satz nicht direkt erneut ausgewählt wird, sofern mehrere Sätze vorhanden sind.

Dadurch entsteht bei wiederholten Durchgängen eine größere sprachliche Variation.
Der Shuffle Bag ist insbesondere dafür gedacht, dass das Erlebnis nicht bei jedem Durchlauf dieselben oder sehr ähnliche Aussagen verwendet.

---

## Separate Shuffle Bags pro Szene

Jede Szene besitzt ihren eigenen Shuffle Bag. Die Auswahl eines Basissatzes in einer Szene beeinflusst daher nicht die Auswahl in einer anderen Szene.
Dadurch können beispielsweise folgende Szenen unabhängig voneinander verwaltet werden:

* Szene 1 mit 5 Basissätzen
* Szene 2 mit 3 Basissätzen
* Szene 3 mit 8 Basissätzen
* Szene 4 mit 1 Basissatz

Die Anzahl der Basissätze muss zwischen den Szenen **nicht identisch** sein. Der Shuffle-Bag-Mechanismus funktioniert unabhängig von der Anzahl der für eine Szene vorhandenen Basissätze, somit macht eine Situation, wie im Beispiel hierdrüber, keinerlei Probleme.

---

## Handanalyse und Vorhersage

Der Shuffle Bag wird für die normalen Szenen verwendet. Die Handanalyse bzw. Vorhersage ist davon ausgenommen und verwendet nicht den normalen Shuffle-Bag-Mechanismus sondern besitzt pro möglicher Vorhersage aktuell nur eine Option.
Mehr Informationen zur Analyse selbst befindet sich auf der entsprechenden [Wiki-Seite](https://github.com/hs-duesseldorf/TheWitch/wiki/Hand-Analyse).

---

# Beispiele für das LLM

Zusätzlich zum aktuell ausgewählten Basissatz können weitere Basissätze derselben Szene als Beispiele in den Prompt aufgenommen werden.
Der aktuell ausgewählte Basissatz wird dabei nicht gleichzeitig als Beispiel verwendet. Diese Beispiele dienen als stilistische Orientierung für das LLM.

Das Modell kann daraus unter anderem ableiten:

* welchen Tonfall die Wahrsagerin verwendet,
* wie lang die Sätze typischerweise sind,
* welchen Rhythmus die Aussagen besitzen,
* wie die Atmosphäre sprachlich umgesetzt wird,
* welche Art von Formulierungen bevorzugt wird.

Die Beispiele dienen dabei nicht dazu, neue Inhalte vorzugeben. Der aktuelle Basissatz bleibt die inhaltliche Grundlage der Antwort.

---

# Szenenspezifische Regeln

Neben den allgemeinen Regeln des System Prompts können einzelne Szenen zusätzliche Regeln besitzen.
Diese Regeln werden in `scene_prompt_builder.py` definiert und beim Erstellen des Scene Prompts ergänzt.

Dadurch können bestimmte Anforderungen nur für einzelne Szenen gelten und so Ausnahmefälle von sonst falschen Ausgaben des LLM's verhindert werden.

Beispiel anhand der ersten Szene:

`scene_1_welcome`
* Für diese Szene werden bestimmte Formulierungen bezüglich des Raums und des Schicksals ausgeschlossen.

Dies ist notwendig um dafür zu sorgen, dass bestimmte Formulierungen nicht mehr generiert werden.
Jegliche Szenenspezifische Regeln existieren als Resultat vom vielen Testen. Demnach sollte man diese Regeln nicht entfernen, außer man hat die jeweiligen Ausnahmefälle über andere Wege gelöst!

---

# `LLMClient`

Der `LLMClient` stellt die Verbindung zwischen der Anwendung und Ollama her, dies geschieht innerhalb von `llm_client.py`.

Es stehen mehrere Möglichkeiten zur LLM-Generierung zur Verfügung:

* `generate()` für die synchrone Generierung.
* `stream_generate()` für die gestreamte Generierung.
* `async_generate()` für die Asynchrone Generierung.
* `generate_text()` als vereinfachter Wrapper für die Textgenerierung.
* `generate_fortune()` als Wrapper für die Generierung von Aussagen.

---

# LLM Generation Parameter

Für die LLM-Anfragen werden unter anderem folgende Parameter verwendet:

```text
temperature     = 0.6
top_p           = 0.8
repeat_penalty  = 1.12
num_predict     = 512
think           = false
```

Die maximale Context-Größe wird über die `.env` Variable:
```env
LLM_MAX_MODEL_LEN=...
```
festgelegt.

---

# Thinking des LLM

Das LLM wird angefragt mit:
```text
think = false
```

Zusätzlich entfernt der `LLMClient` eventuell vorhandene `<think>...</think>`-Blöcke aus der Antwort.
Dadurch wird verhindert, dass interne Überlegungen des Modells an die TTS-Pipeline weitergegeben und anschließend gesprochen werden.

---

# Fehlerbehandlung des LLM

Fehlgeschlagene LLM-Anfragen werden automatisch erneut versucht. Der `LLMClient` verwendet dafür bis zu **5 Versuche**.

Dadurch können beispielsweise temporäre Verbindungsprobleme oder kurzfristige Probleme des Ollama-Servers abgefangen werden.

---

# Speech Pipeline

## `speech_pipeline.py`

Die `SpeechPipeline` verbindet die verschiedenen Sprachkomponenten miteinander.

Sie verwaltet insbesondere:
* den `LLMClient`,
* den `TTSClient`,
* den `AudioPlayer`,
* den aktuellen Status der Sprachgenerierung,
* die Fehlerbehandlung,
* das Starten und Beenden der Audio-Wiedergabe.

Mögliche Zustände der Pipeline sind unter anderem:
* `idle`
* `llm`
* `tts_stream`
* `done`

---

# Textgenerierung

Die Pipeline startet zunächst die LLM-Generierung.

Während dieser Phase befindet sie sich im Zustand `llm`.

Nach erfolgreicher Generierung wird der erzeugte Text an den TTS-Prozess weitergegeben.

Eine leere Antwort des LLM wird als Fehler behandelt.

---

# Textnormalisierung

Bevor der Text an das TTS-System weitergegeben wird, kann er über:
```python
normalize_llm_text(text)
```
bereinigt werden.

Dabei werden unter anderem:
* Unicode normalisiert,
* Zeilenumbrüche bereinigt,
* Tabs entfernt,
* Markdown-Formatierungen entfernt,
* Listenformatierungen entfernt,
* Sonderzeichen bereinigt,
* bestimmte Zeichen in sprachlich geeignete Formen umgewandelt.

Beispiele:
```text
&  → und
%  → Prozent
€  → Euro
```

Die Normalisierung sorgt dafür, dass der Text besser für die anschließende Sprachsynthese geeignet ist.

---

# TTS

## Verwendetes Base Model

Das TTS Base Model wird ebenfalls über die `.env` Datei festgelegt:
```env
WITCH_TTS_BASE_MODEL=Qwen/Qwen3-TTS-12Hz-0.6B-Base
```

Das TTS-Modell läuft auf dem Server und wird für die eigentliche Sprachsynthese verwendet.

---

# Voice Cloning

Das TTS-System kann eine vorhandene Beispiel-Audiodatei als Grundlage für Voice Cloning verwenden.
Diese Referenz-Audiodatei wird gespeichert unter `ArtificialIntelligence\servers\tts\custom_voices\voice_anchor.wav`.
Wenn eine passende Beispielaufnahme vorhanden ist, wird diese als Voice Reference verwendet.
Dabei ist der konfigurierte Anchor Text besonders wichtig.

Die `.env` Variable lautet:
```env
WITCH_TTS_ANCHOR_TEXT=Schließen Sie ihre Augen. Zeigen Sie mir ihre Hand.
```

Dieser Text muss **exakt dem Text entsprechen, der in der Beispiel-Audiodatei gesprochen wird**.
Die Variable beschreibt somit den tatsächlichen gesprochenen Inhalt der Referenzaufnahme, sodass das Voice Cloning besser funktioniert.

---

# Voice Design als Alternative zu Voice Cloning

Falls keine Beispiel-Audiodatei für das TTS Base Model vorhanden ist, kann stattdessen über das **VoiceDesign-Modell** eine Stimme erzeugt werden.

Dafür werden folgende Variablen verwendet:
```env
WITCH_TTS_VOICE_DESIGN_MODEL=Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign
WITCH_TTS_VOICE_DESCRIPTION=...
```

Die Voice Description beschreibt die gewünschte Stimme hinsichtlich:

* Geschlecht,
* Alter,
* Geschwindigkeit,
* Tonhöhe,
* Wärme,
* Emotionalität,
* Aussprache,
* Rhythmus,
* Akzent,
* allgemeiner Atmosphäre.

Das VoiceDesign-Modell erzeugt daraus eine Referenzaufnahme, die anschließend als Grundlage für die TTS-Stimme verwendet werden kann.

---

# Voice Reference

Die vom VoiceDesign-Prozess erzeugte Audiodatei wird überprüft.

Das erwartete Format ist:
* WAV
* Mono
* 24.000 Hz
* 16 Bit

Anschließend wird überschüssige Stille am Ende der Aufnahme entfernt.

Die bereinigte Aufnahme wird als Voice Anchor gespeichert. Vorhandene Voice-Manifeste und Profile werden dabei entfernt, damit anschließend ein neues Profil aus der aktuellen Referenz erstellt werden kann.

Der nächste Schritt kann anschließend über:

```text
witch-compose tts
```

ausgeführt werden.

---

# TTS Generation Parameter

Die TTS-Generierung besitzt eigene Parameter in der `.env` welche zu stabileren Ergebnissen führen.

```env
WITCH_TTS_TEMPERATURE=0.9
```

Die Temperature beeinflusst die Variabilität der TTS-Generierung.
Ein höherer Wert ermöglicht grundsätzlich mehr Variation bei der Generierung, kommt jedoch aber auch mit mehr instabilität.


```env
WITCH_TTS_REPETITION_PENALTY=1.05
```

Die Repetition Penalty reduziert wiederholende Sequenzen während der Generierung.
Diese ist etwas erhöht um einen unendlichen Loop zu verhindern.
Der `TTSClient` berücksichtigt die konfigurierte maximale Audiodauer während des Streamings.

# `TTSClient`

Die Datei `tts_client.py` übernimmt die Kommunikation mit dem TTS-Server.

Dessen zentrale Methode ist:
```python
stream_synthesize(text)
```

Der Text wird übergeben an den TTS-Endpoint `/v1/audio/speech`.

Das zurückgegebene Audio wird anschließend als `AudioFrame` verarbeitet.

Ein `AudioFrame` enthält unter anderem:

* Audio-Daten
* Sample Rate
* Audioformat
* MIME-Type

---

# TTS Audio Streaming

Das TTS-System liefert das Audio gestreamt zurück.
Die Standardgröße eines Audio-Chunks beträgt:

```text
100 ms
```
Dadurch muss nicht gewartet werden, bis das komplette Audio erzeugt wurde.

Stattdessen können bereits erzeugte Audio-Chunks an den `AudioPlayer` weitergegeben und abgespielt werden, während der TTS-Server noch weitere Audio-Daten erzeugt.

---

# AudioPlayer

## `audio_player.py`

Der `AudioPlayer` übernimmt die Verarbeitung und Ausgabe des vom TTS erzeugten Audios. Zu dessen Aufgaben gehören:
* Audio-Konvertierung
* Resampling
* Mono-zu-Stereo-Konvertierung
* Buffering
* Prebuffering
* Streaming
* Auswahl des Audioausgabegeräts
* Virtual-Cable-Unterstützung
* Speaker Delay
* Synchronisation
* Behandlung von Audio-Underruns
* Verwerfen alter Wiedergaben

---

# Audioformat

Das TTS-System arbeitet mit Audio mit:
* 24.000 Hz
* 16 Bit
* Mono PCM

Der `AudioPlayer` verwendet für die eigentliche Audioausgabe intern:

* 48.000 Hz
* Stereo
* Float32

Wenn das Eingangsaudio eine andere Samplingrate besitzt, wird es automatisch auf die benötigte Samplingrate umgerechnet. Dafür wird `scipy.signal.resample_poly` verwendet.

Mono-Audio wird anschließend auf zwei Kanäle dupliziert.

---

# Prebuffering

Der `AudioPlayer` kann zunächst eine bestimmte Menge an Audio puffern, bevor die Wiedergabe gestartet wird.
Dadurch wird verhindert, dass die Wiedergabe sofort beginnt und anschließend aufgrund fehlender neuer TTS-Daten unterbrochen wird.

Der Prebuffer wird über `WITCH_AUDIO_PREBUFFER_SECONDS` in der `.env` festgelegt.
Die Wiedergabe beginnt, sobald genügend Audio vorhanden ist oder bereits feststeht, dass keine weiteren Audiodaten mehr kommen.

---

# Audio Bridge und Virtual Cable

Die erzeugten Audio-Daten werden über eine Audio Bridge beziehungsweise ein Virtual Audio Cable ausgegeben.
Dies ist wichtig, damit das Sprachsignal zusätzlich von **Unreal Engine** verarbeitet werden kann.

Der entsprechende Parameter in der `.env` lautet:
```env
WITCH_VIRTUAL_CABLE_NAME=CABLE Input (VB-Audio Virtual Cable)
```

Der `AudioPlayer` sucht anhand dieses Namens nach dem entsprechenden Virtual-Cable-Ausgabegerät.
Das Virtual Cable wird insbesondere dafür verwendet, das erzeugte Sprachsignal in Unreal für das **Lip-Syncing** bereitzustellen.

---

# Speaker Delay und Lip-Sync

Für die Synchronisation zwischen der Audioausgabe und dem Lip-Syncing in Unreal kann ein Delay eingestellt werden.
Der entsprechende `.env` Parameter lautet:
```env
WITCH_SPEAKER_DELAY_SECONDS=0.225
```
Das Delay ermöglicht es, die tatsächliche Lautsprecherausgabe zeitlich so anzupassen, dass die Animation und die Sprache möglichst synchron erscheinen.
Der `AudioPlayer` fügt entsprechend der konfigurierten Verzögerung Stille vor der normalen Lautsprecherausgabe ein.
Der Parameter sollte daher angepasst werden, wenn Audio und Lip-Sync sichtbar nicht exakt übereinstimmen!

---

# Audioausgabegeräte

Der `AudioPlayer` erkennt verfügbare Audioausgabegeräte automatisch.
Das konfigurierte Virtual Cable wird anhand von:
```env
WITCH_VIRTUAL_CABLE_NAME
```
identifiziert.

Unter Linux werden Audio-Geräte zusätzlich nach verschiedenen Kriterien priorisiert. Dabei werden unter anderem PipeWire-, PulseAudio- und analoge Stereo-Ausgänge berücksichtigt.

Auf anderen Plattformen wird bei der Suche nach einem Virtual Cable zusätzlich die Host-API berücksichtigt. Wenn möglich wird ein Virtual Cable über WASAPI bevorzugt. Falls ein Windows/Mac Gerät dieses Virtual Cable nicht besitzt kann man es [hier finden und herunterladen](https://vb-audio.com/Cable/) , wonach man das Gerät einmal neustarten muss bevor das Audio Cable vollständig funktioniert.

---

# Audio Queues

Das TTS-Audio wird über Queues an die eigentliche Audioausgabe weitergegeben.
Der `AudioPlayer` verarbeitet die Audio-Chunks kontinuierlich und gibt sie über den Audio Callback an das jeweilige Audioausgabegerät weiter.

Durch diese Architektur kann der TTS-Stream bereits abgespielt werden, während weitere Audio-Chunks noch vom TTS-Server erzeugt werden.

---

# Audio Underruns

Wenn der Audio Callback keine neuen Daten erhält, obwohl die Wiedergabe noch nicht abgeschlossen ist, wird ein **Audio Underrun** erkannt.
In diesem Fall wird der verfügbare Output-Buffer mit Stille aufgefüllt. Die Underruns werden gezählt und regelmäßig geloggt.

Viele Underruns können auf Probleme bei der Audio-Generierung, beim Streaming oder bei der Performance des Systems hinweisen.

---

# Playback Generations

Der `AudioPlayer` verwendet sogenannte **Playback Generations**. Jede neue Wiedergabe erhält eine eigene Generation.

Wenn eine neue Wiedergabe gestartet oder die aktuelle Wiedergabe abgebrochen wird, werden ältere Audio-Daten ungültig.

Dadurch wird verhindert, dass beispielsweise Audio einer vorherigen Szene noch abgespielt wird, obwohl bereits eine neue Szene gestartet wurde.

---

# Wiedergabe beenden

Wenn der TTS-Stream keine weiteren Audio-Chunks mehr liefert, ruft die `SpeechPipeline`die Methode `player.finish()` auf.
Dadurch wird dem `AudioPlayer` signalisiert, dass keine weiteren Audio-Daten erwartet werden.

Bereits gepufferte Daten werden trotzdem vollständig abgespielt.

Anschließend wartet `await player.wait_for_playback()` bis die Wiedergabe vollständig abgeschlossen ist.

---

# Wiedergabe abbrechen

Eine laufende Wiedergabe kann über die Methode `stop_player()` abgebrochen werden.

Dabei werden unter anderem:
* aktuelle Audio-Queues geleert,
* alte Playback-Generationen ungültig gemacht,
* noch nicht abgespielte Audio-Daten verworfen,
* interne Audio-Puffer zurückgesetzt.

Dadurch kann anschließend eine neue Wiedergabe sauber gestartet werden.

---

# Fehlerbehandlung der Speech Pipeline

Die `SpeechPipeline` besitzt zusätzlich zum Retry-System des `LLMClient` eine eigene Fehlerbehandlung.
Die Wartezeit zwischen erneuten Versuchen liegt bei 2 Sekunden und wird nach Fehlern schrittweise erhöht. Die maximale Wartezeit beträgt 60 Sekunden.

Damit können sowohl kurzfristige LLM-Probleme als auch temporäre Serverprobleme besser abgefangen werden.

---

# Relevante `.env` Konfiguration

Die wichtigsten Einstellungen für LLM und TTS befinden sich in der `.env`.

## LLM

```env
WITCH_OLLAMA_MODEL=hf.co/unsloth/Qwen3-8B-GGUF:Qwen3-8B-Q4_K_M.gguf
LLM_MAX_MODEL_LEN=...
```

`WITCH_OLLAMA_MODEL` bestimmt das verwendete Ollama-Modell.

`LLM_MAX_MODEL_LEN` bestimmt die maximale Context-Größe.

---

## TTS

```env
WITCH_TTS_BASE_MODEL=Qwen/Qwen3-TTS-12Hz-0.6B-Base
```

Diese Variable bestimmt das verwendete TTS Base Model.

---

## Voice Cloning

```env
WITCH_TTS_ANCHOR_TEXT=Schließen Sie ihre Augen. Zeigen Sie mir ihre Hand.
```

Der Anchor Text muss exakt dem Text entsprechen, der in der verwendeten Voice-Reference-Audiodatei gesprochen wird.

---

## Voice Design

Wenn keine geeignete Beispielaufnahme für Voice Cloning vorhanden ist:

```env
WITCH_TTS_VOICE_DESIGN_MODEL=Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign

WITCH_TTS_VOICE_DESCRIPTION=...
```

---

## TTS Generation

```env
WITCH_TTS_TEMPERATURE=0.9
WITCH_TTS_REPETITION_PENALTY=1.05
WITCH_TTS_MAX_DURATION_SECONDS=120
```

Diese Werte steuern die Eigenschaften der TTS-Generierung und begrenzen die maximale Audiodauer.

---

## Audio Bridge / Unreal

```env
WITCH_VIRTUAL_CABLE_NAME=CABLE Input (VB-Audio Virtual Cable)
WITCH_SPEAKER_DELAY_SECONDS=0.225
```

`WITCH_VIRTUAL_CABLE_NAME` bestimmt das Virtual Audio Cable, über das das Audiosignal an Unreal weitergegeben wird.

`WITCH_SPEAKER_DELAY_SECONDS` bestimmt die Verzögerung der normalen Lautsprecherausgabe und wird insbesondere zur Abstimmung des Lip-Syncings verwendet.

---

# Hinweise zur Verwendung

## Änderung der Basissätze

Wenn neue Aussagen für eine Szene benötigt werden, sollten diese in der entsprechenden Szene der `package.json` ergänzt werden.

Dabei ist zu beachten:

* Die Basissätze sollten die **inhaltliche Aussage** definieren.
* Stilistische Formulierungen müssen nicht vollständig vorgegeben werden.
* Das LLM übernimmt die natürliche Umformulierung.
* Mehrere Basissätze pro Szene sorgen für eine größere Variation.
* Die Szenen dürfen unterschiedlich viele Basissätze besitzen.
* Der Shuffle Bag funktioniert unabhängig von der Anzahl der Basissätze.

Es ist daher nicht notwendig, für jede Szene dieselbe Anzahl an Basissätzen zu definieren.

---

## Voice Cloning

Wenn eine Voice-Reference-Audiodatei verwendet wird, muss besonders auf `WITCH_TTS_ANCHOR_TEXT` geachtet werden.
Der Text muss exakt dem entsprechen, was in der Audiodatei gesprochen wird.

Wenn beispielsweise die Audiodatei sagt:

```text
Schließen Sie ihre Augen. Zeigen Sie mir ihre Hand.
```

muss auch die `.env` Variable genau diesen Text enthalten:

```env
WITCH_TTS_ANCHOR_TEXT=Schließen Sie ihre Augen. Zeigen Sie mir ihre Hand.
```

Schon kleine Änderungen am gesprochenen Inhalt können dazu führen, dass die Referenz nicht korrekt verarbeitet wird!

---

## Keine Voice-Reference vorhanden

Wenn keine geeignete Voice-Reference vorhanden ist, kann über das VoiceDesign-Modell eine Stimme erzeugt werden.

In diesem Fall sollten insbesondere folgende Variablen überprüft werden:

```env
WITCH_TTS_VOICE_DESIGN_MODEL
WITCH_TTS_VOICE_DESCRIPTION
```

Die Voice Description sollte möglichst genau beschreiben, wie die gewünschte Stimme klingen soll.

Nach dem Erstellen der Voice Reference kann über:

```text
witch-compose tts
```

das entsprechende TTS-Setup erstellt werden.

---

## Lip-Sync anpassen

Wenn die Lippenbewegungen in Unreal nicht synchron zur tatsächlichen Sprachausgabe wirken, sollte zunächst:

```env
WITCH_SPEAKER_DELAY_SECONDS
```
angepasst werden.

Der aktuell verwendete Wert ist:

```env
WITCH_SPEAKER_DELAY_SECONDS=0.225
```

Je nach System, Audio-Hardware und Verarbeitungskette kann ein anderer Wert notwendig sein.

Das Delay sollte deshalb praktisch anhand der tatsächlichen Synchronisation zwischen Audio und Unreal angepasst werden.

---

## Virtual Cable

Wenn Unreal kein Audiosignal für das Lip-Syncing erhält, sollte zunächst überprüft werden, ob:

```env
WITCH_VIRTUAL_CABLE_NAME
```

dem tatsächlich installierten und verfügbaren Audio-Gerätenamen entspricht.

Aktuell ist konfiguriert:

```env
WITCH_VIRTUAL_CABLE_NAME=CABLE Input (VB-Audio Virtual Cable)
```
Der Name muss mit dem vom Betriebssystem erkannten Virtual-Cable-Gerät übereinstimmen.

---

## TTS-Variabilität

Die TTS-Parameter:

```env
WITCH_TTS_TEMPERATURE=0.9
WITCH_TTS_REPETITION_PENALTY=1.05
```

sollten nur angepasst werden, wenn die Sprachgenerierung selbst verändert werden soll.
Für die inhaltliche Variation der Szenen sollte dagegen primär das **Shuffle-Bag-System der Basissätze** verwendet werden.
Dadurch bleibt der Inhalt kontrolliert, während die konkrete Formulierung durch das LLM und die Sprachsynthese variieren kann.
