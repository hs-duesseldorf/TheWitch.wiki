# WebSockets

Die WebSocket-Kommunikation bildet das Echtzeit-Transportnetzwerk der Installation. Bilder, Events, Zustandsänderungen und Debug-Informationen werden zwischen den einzelnen Komponenten übertragen, ohne dass ein Client über wiederholte HTTP-Requests auf neue Daten warten muss.

In diesem Projekt laufen die wichtigsten Verbindungen zwischen:

- ImageProcessing
- ArtificialIntelligence
- Debug-UI
- 3D-/Unreal-Anbindung
- manuellen Test- und Simulationsclients

## 1. Architekturprinzip

Das System verwendet einen zentralen WebSocket-Server, der mehrere Pfade verwaltet. Jeder Pfad ist eine eigene Kommunikationsroute mit eigener Client-Gruppe und eigener Logik.

Die Struktur ist bewusst einfach:

- ein Server wartet auf Verbindungen
- Clients verbinden sich auf einem definierten Pfad
- Nachrichten werden auf den jeweiligen Pfad verteilt
- ein Callback verarbeitet eingehende Nachrichten

Damit bleiben die einzelnen Komponenten entkoppelt. Ein Client muss nicht wissen, wie andere Module implementiert sind; er sendet nur Daten an seinen Pfad und verarbeitet die Ereignisse, die für diesen Pfad bestimmt sind.

## 2. WebSocket-Server

Der zentrale Server liegt in [TheWitch/ArtificialIntelligence/websocket/websocket_server.py](TheWitch/ArtificialIntelligence/websocket/websocket_server.py). Er verwaltet:

- Host und Port
- eine Route-Liste
- aktive Verbindungen pro Pfad
- den Verbindungs- und Disconnect-Lifecycle
- das Senden von Broadcasts oder Direktnachrichten

Wichtige Funktionen:

- `add_route(path, callback)` registriert eine neue Kommunikationsroute
- `broadcast(message, path, exclude)` sendet eine Nachricht an alle Clients eines Pfads
- `send_to(connection, message)` sendet eine Nachricht an genau einen Client
- `_handler(websocket, path)` verarbeitet eingehende Verbindungen und Nachrichten
- `start()` startet den Server und hält ihn laufend aktiv

Der Server akzeptiert Verbindungen auf definierte Pfade und weist jede Verbindung der passenden Route zu. Ist kein Route-Pfad vorhanden, schließt er die Verbindung sofort.

## 3. Routing und Pfade

Die Server-Logik arbeitet mit klaren Pfad-Definitionen. Jeder Pfad entspricht einer fachlichen Funktion oder einem Datenstrom. Typische Beispiele aus dem Projekt sind:

- `/ws/ip-ai` – Daten aus der Bildverarbeitung an die KI
- `/ws/ip-ai-video` – Videostream oder Bildübertragungen
- `/ws/ip-roi` – region-of-interest Bilddaten
- `/ws/ai-3d` – Datenfluss zwischen KI und 3D-/Unreal-Teil
- `/ws/manual-debug` – Debug- und Simulationszugang

Ein Pfad ist damit nicht nur eine URL, sondern ein klar definierter Kommunikationskanal mit eigener Semantik.

## 4. Clients

Clients sind alle Komponenten, die sich mit dem WebSocket-Server verbinden. Das können sein:

- Bildverarbeitungsservice
- KI-Runtime
- Debug-UI
- Test-Clients
- 3D- oder Unreal-Anbindung

Ein Client verbindet sich auf einem Pfad und bleibt solange offen, wie er aktiv ist. Der Server merkt sich alle Verbindungen pro Route und verteilt Nachrichten nur an die relevanten Endpunkte.

Ein Beispiel für einen simplen Client findet sich in [websockets/client.py](websockets/client.py). Dort wird eine Verbindung zu einem Server aufgebaut, eine Nachricht gesendet und eine Antwort empfangen.

## 5. Message-Parser und Event-Deserialisierung

Die Transformationsschicht für eingehende Nachrichten liegt in [TheWitch/ArtificialIntelligence/websocket/message_parser.py](TheWitch/ArtificialIntelligence/websocket/message_parser.py).

Die Aufgabe des Parsers ist einfach und zentral:

- Zeichenketten oder Bytes aus dem WebSocket werden gelesen
- sie werden als UTF-8 dekodiert
- der JSON-Inhalt wird in ein starkes Event-Objekt umgewandelt

Wenn die Nachricht fehlerhaft ist, wird sie verworfen und geloggt. Dadurch bleibt der restliche Systemteil robust und verarbeitet nur valide Daten.

## 6. EventChannel

Der `EventChannel` in [TheWitch/ArtificialIntelligence/websocket/event_channel.py](TheWitch/ArtificialIntelligence/websocket/event_channel.py) ist die Brücke zwischen den WebSocket-Transportdaten und den weiterverarbeitenden Modulen.

Er hält die Verantwortung für:

- das Decoding von eingehenden Nachrichten
- das Encoden von Events vor dem Senden
- das Broadcasten an alle Clients eines Pfads
- das Senden an einen einzelnen Client
- die Angabe eines Standard-Origins für die Nachrichten

Die zentrale Funktionalität ist damit:

- `decode(message)` liest die eingehende Nachricht und liefert ein verarbeitbares Event
- `broadcast(event)` verteilt ein Event auf alle Verbindungen eines Pfads
- `send_to(connection, event)` sendet es gezielt an einen Client
- `_encode(event)` serialisiert ein Event als JSON

Diese Schicht verhindert, dass die einzelnen Module selbst mit Serialisierung, Pfaden und Transportformaten umgehen müssen.

## 7. Message-Flow im Überblick

Ein typischer Datenfluss sieht so aus:

1. Ein Client stellt eine Verbindung zu einem Pfad her.
2. Der Server registriert die Verbindung im passenden Route-Set.
3. Der Client sendet eine Nachricht.
4. Der Server ruft den zugehörigen Callback auf.
5. Der Parser dekodiert die Nachricht in ein Event-Objekt.
6. Der EventChannel verteilt oder weiterführt das Event.
7. Die Zielkomponente verarbeitet das Event und antwortet ggf. mit einem eigenen Broadcast.

Damit bleibt der Kommunikationsfluss reproduzierbar und einfach zu debuggen.

## 8. Fehler- und Robustheitsverhalten

Der Server behandelt Verbindungsfehler bewusst defensiv:

- unzugängliche Pfade werden abgewiesen
- abgebrochene Verbindungen werden aus der Route entfernt
- Fehler beim Senden werden geloggt
- fehlende Clients auf einem Pfad werden nicht weiter verarbeitet

Dadurch werden einzelne fehlerhafte Verbindungen nicht zum Ausfall des gesamten Systems.

## 9. Bedeutung für die Gesamtarchitektur

WebSockets sind hier die verbindende Schicht zwischen den einzelnen Teilsystemen. Sie sorgen dafür, dass Daten in Echtzeit zwischen Komponenten ausgetauscht werden können, ohne einen kompletten Anfrage-/Antwort-Mechanismus für jede Nachricht zu benötigen.

Das macht das System für:

- Live-Bildübertragungen
- Event-Streaming
- State- und UI-Updates
- Debug- und Test-Szenarien

insgesamt deutlich flexibler und reaktionsfähiger.

## 10. Technische Zusammenfassung

Die WebSocket-Architektur ist in diesem Projekt bewusst modular aufgebaut:

- Server verwaltet Pfade und Clients
- Parser dekodiert Nachrichten
- EventChannel kapselt Serialisierung und Verteilung
- Clients senden und empfangen auf klaren Kommunikationskanälen

Diese Aufteilung macht das System wartbar, testbar und leicht erweiterbar, auch wenn neue Sensor- oder UI-Komponenten ergänzt werden.
