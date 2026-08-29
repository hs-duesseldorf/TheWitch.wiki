## Überblick

Die Hand-Analyse ist die Logik, die aus den Messwerten einer Hand ein elementbezogenes Ergebnis ableitet. Die zentrale Implementierung liegt in [TheWitch/ArtificialIntelligence/analysis/hand_analyzer.py](TheWitch/ArtificialIntelligence/analysis/hand_analyzer.py). Sie verarbeitet ein `HandEvent`, berechnet aus den Längen und Proportionen der Hand ein elementweises Bewertungsschema und erzeugt anschließend den Prompt für die sprachliche Auswertung.

Der Ablauf ist strukturiert:

1. `HandEvent.lengths` wird ausgelesen.
2. Aus den Handmaßen werden geometrische Merkmale berechnet.
3. Für jedes Element wird ein eigener Score erzeugt.
4. Die Scores werden normalisiert und nach Relevanz sortiert.
5. Die passenden Deutungsblöcke aus [TheWitch/ArtificialIntelligence/package.json](TheWitch/ArtificialIntelligence/package.json) werden geladen.
6. Der finale Prompt für die Sprachgenerierung wird zusammengesetzt.

## Eingabedaten

`build_result(lengths: dict[str, float])` erwartet ein Dictionary mit Handmaßen, typischerweise:

- `palm_width`
- `palm_height`
- `index_length`
- `middle_length`
- `ring_length`
- `pinky_length`

Diese Werte stammen aus dem `HandEvent`. Wenn die relevanten Größen fehlen oder nicht sinnvoll sind, wird die Analyse abgebrochen.

## Elementdefinition

Die Elementliste ist fest gesetzt:

- `holz`
- `feuer`
- `erde`
- `metall`
- `wasser`

Diese Reihenfolge ist wichtig, da die spätere Sortierung der Scores und die Auswahl der Elemente direkt auf diesem Schema aufbauen.

## Feature-Extraktion

`extract_features(lengths)` erzeugt zwei zentrale Kennwerte:

- `palm_aspect_ratio = palm_width / palm_height`
- `finger_length_ratio = average_finger_length / palm_height`

Diese Werte beschreiben die relative Form der Hand. Sie sind die Grundlage für die elementbezogene Bewertung und ermöglichen eine robuste Unterscheidung zwischen breiten, schmalen, langen und kompakten Handformen.

## Score-Berechnung

Die Analyse verwendet feste geometrische Konstanten und Winkel:

- `PALM_CENTER = 0.6524`
- `FINGER_CENTER = 0.8286`
- `PALM_SCALE = 15.0`
- `FINGER_SCALE = 10.0`

Die Elemente sind im Kreis angeordnet:

- `holz`: 0°
- `wasser`: 72°
- `feuer`: 144°
- `metall`: 216°
- `erde`: 288°

`compute_raw_scores(features)` projiziert die Formmerkmale entlang dieser Richtungen. Dadurch entsteht für jedes Element ein Rohscore, der die Ausprägung dieses Elements in der aktuellen Handform beschreibt.

## Normalisierung und Zustandsklassifikation

Für jedes Element gibt es statistische Referenzwerte in `RAW_SCORE_STATS`:

- Mittelwert
- Standardabweichung

`normalize_scores(raw_scores)` standardisiert die Rohwerte. So werden verschiedene Handgrößen und Proportionen vergleichbar, obwohl die absolute Geometrie der Hände varieiert. Danach bestimmt `determine_states(normalized_scores)` den Zustand jedes Elements:

- `zu_stark`
- `zu_schwach`
- `in_balance`

Die Grenzwerte sind fest gesetzt:

- `STRONG_THRESHOLD = 1.0`
- `WEAK_THRESHOLD = -1.0`

## Confidence und Grenzfall

`compute_confidence(scores)` berechnet den Abstand zwischen dem besten und dem zweitbesten Score. Der Schwellwert ist:

- `CONFIDENCE_THRESHOLD = 0.2`

Wenn dieser Abstand klein ist, gilt die Hand als Grenzfall. In diesem Zustand setzt `is_border_hand` auf `True`, und die Interpretation greift auf Mischformen wie `holz-wasser` oder `feuer-metall` zurück, statt nur ein einziges dominantes Element zu wählen.

## Ergebnisbildung

`build_result(lengths)` liefert ein Dictionary mit der kompletten Bewertung:

- `element_scores_raw`
- `element_scores_normalized`
- `element_states`
- `dominant_element`
- `second_element`
- `weakest_element`
- `confidence`
- `is_border_hand`

Der Auswahlprozess funktioniert so:

1. Die normalisierten Scores werden sortiert.
2. Das höchste Element wird als dominant gewählt.
3. Das nächstbeste Element wird als zweites Element gesetzt.
4. Das niedrigste Element wird als schwächstes Element verwendet.

## Textauswahl aus der Paketkonfiguration

Die Deutungsblöcke liegen in [TheWitch/ArtificialIntelligence/package.json](TheWitch/ArtificialIntelligence/package.json) unter `hand_analysis`. Dort stehen die Texte für die verschiedenen Ausprägungen:

- `shot_1`
- `shot_3`
- `shot_4`
- `shot_5`

`_get_lines(result)` wählt aus diesen Blöcken die passenden Aussagen aus. Im Normalfall ist das dominante Element der Schlüssel. Wenn `is_border_hand` aktiv ist, wird eine Kombination wie `holz-wasser` oder `feuer-metall` verwendet. Danach wird zusätzlich der Text für das schwächste Element ergänzt.

Dieser Schritt übersetzt die numerische Bewertung in eine sprachlich nutzbare Interpretation.

## Prompt-Konstruktion

`_get_base_texts(result)` bündelt die gewählten Textbausteine zu einem gemeinsamen Basis-Text. Anschließend wird dieser in das feste System-Template eingebettet, das die Regeln der finalen Ausgabe definiert:

- Deutsch als Ausgabe-Sprache
- nur die finale gesprochene Antwort
- keine Markdown-Struktur
- keine zusätzlichen Fiktionselemente
- das Element muss ausdrücklich genannt werden
- Tonalität: weise, düster, konkret

`HandAnalyzer.build_prompt()` setzt daraus den finalen Prompt zusammen. Dabei werden der Triggerzustand, die Handseite und die ausgewählten Deutungsbausteine kombiniert. Wenn keine gültigen Handmaße vorliegen, wird kein Prompt erzeugt.

## Technische Bedeutung

Die Implementierung verfolgt eine erklärbare, nachvollziehbare Strategie statt eine vollständig schwarze Klassifikationslogik. Die Hand wird in ein kleines, gut durchschaubares Merkmalsmodell reduziert, bewertet und anschließend an sprachliche Textvorlagen gekoppelt. Dadurch bleibt die Analyse leicht anpassbar und transparent.

## Hinweise zur Verwendung

- Die aktuelle Implementierung nutzt keine externen `rf`-, `xgb`- oder `mlp`-Modelle im aktuellen Branch.
- Wenn Messdaten unvollständig sind, wird die Analyse abgebrochen.
- Grenzfälle werden bewusst als Mischformen behandelt, damit das Ergebnis nicht künstlich zu scharf ausfällt.
- Die sprachliche Auswertung hängt direkt an der Paketkonfiguration und kann ohne Änderungen in der Python-Logik angepasst werden.

## Standardablauf

Ein typischer Ablauf in der Anwendung ist:

1. Die Hand wird erkannt und die Messdaten werden verfügbar.
2. `extract_features()` berechnet die Formmerkmale.
3. `compute_raw_scores()` erzeugt das Elementprofil.
4. `build_result()` bestimmt Dominanz, zweites Element und schwächstes Element.
5. `_get_lines()` lädt die passenden Deutungsblöcke.
6. `build_prompt()` erzeugt den finalen Sprachprompt.
7. Die Ausgabe wird für die Sprachausgabe oder die UI weiterverarbeitet.

Damit bildet die Hand-Analyse die Verbindung zwischen Messdaten und textueller Interpretation.
