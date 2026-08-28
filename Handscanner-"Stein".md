# 1. Überblick
## 1.1 Kurzbeschreibung
Im Rahmen des Projekts wurde eine interaktive Installation mit einer virtuellen 3D-Wahrsagerin entwickelt. Ein zentraler Bestandteil der Installation ist eine Kiste im Stein-Design, in die die teilnehmende Person ihre Hand legt. Die virtuelle Wahrsagerin reagiert in Echtzeit auf die dargebotene Hand und interagiert mit der Person.  
Im Inneren der Kiste befinden sich aktuell eine Kamera, ein Sensor, eine Beleuchtung sowie ein NVIDIA Jetson als zentrale Recheneinheit. Mithilfe dieser Komponenten wird die Hand erfasst und die für die Interaktion benötigte Hard- und Software miteinander verbunden.  
Die Kiste dient dabei nicht nur als technische Unterbringung der Komponenten. Durch ihre Gestaltung als Stein ist sie gleichzeitig Teil der Inszenierung und bildet die physische Schnittstelle zwischen der teilnehmenden Person und der virtuellen Wahrsagerin.

## 1.2 Ziel des Projekts
Ziel des Projekts war die Entwicklung einer virtuellen Wahrsagerin, die aus der Hand einer teilnehmenden Person liest. Dafür soll die Installation erkennen und darauf reagieren können, wenn eine Hand in die dafür vorgesehene Kiste gelegt wird.  
Die virtuelle Wahrsagerin soll die dargebotene Hand in ihre Interaktion einbeziehen und mit der teilnehmenden Person sprechen. Dadurch soll der Eindruck entstehen, dass die Wahrsagerin die Hand der Person wahrnimmt und auf Grundlage dieser eine individuelle Wahrsagung durchführt.  
Die physische Installation und die virtuelle 3D-Wahrsagerin bilden hierfür ein zusammenhängendes interaktives System.

## 1.3 Aktueller Stand
Die Kiste wurde hinsichtlich ihrer Abmessungen an die benötigte Position und Höhe der Kamera angepasst sowie an verschiedene Handgrößen.
Die Kamera wird über einen NVIDIA Jetson angesteuert. Dieser ist auf der Rückseite der Kiste an einer Metallplatte befestigt und bildet die zentrale Recheneinheit des Systems. Über ihn werden unter anderem die Kamera, der Sensor und die Beleuchtung mit der für die Installation benötigten Software zusammengeführt.  
Der aktuelle Aufbau ist funktionsfähig, bietet jedoch noch Möglichkeiten zur Weiterentwicklung. Im Inneren der Kiste befinden sich beispielsweise mehrere einzelne Kabel. Für eine übersichtlichere und wartungsfreundlichere Konstruktion könnten diese zukünftig gebündelt beziehungsweise nach Möglichkeit zu einer gemeinsamen Kabelführung zusammengeführt werden.  
Auch die rückseitige Metallplatte stellt derzeit noch eine vorläufige Lösung dar und ist lediglich mit Stoff abgedeckt. Für eine zukünftige Version der Installation könnte hier eine dauerhafte Verkleidung entwickelt werden, die sich optisch besser in das Stein-Design integriert und gleichzeitig weiterhin einen einfachen Zugang zur verbauten Technik ermöglicht.

# 2. Funktionsweise des Gesamtsystems
Die Kiste bildet die physische Schnittstelle zwischen der teilnehmenden Person und der virtuellen Wahrsagerin. Legt eine Person ihre Hand in die dafür vorgesehene Öffnung, wird diese durch die integrierte Beleuchtung ausgeleuchtet und von der Kamera erfasst. Ein zusätzlicher Sensor erkennt, ob sich eine Hand innerhalb der Kiste befindet.
Die Kamera, der Sensor und die Beleuchtung sind mit dem NVIDIA Jetson verbunden. Dieser dient als zentrale Recheneinheit und stellt die Verbindung zwischen der in der Kiste verbauten Hardware und der Software der virtuellen Wahrsagerin her.
Die genaue Einrichtung und Bedienung der Software wird in einer separaten Software-Dokumentation beschrieben.

# 3. Hardware
## 3.1 Übersicht der Komponenten
Die Hardware der Installation ist größtenteils innerhalb der Kiste beziehungsweise an deren Rückseite verbaut. Der NVIDIA Jetson bildet dabei die zentrale Recheneinheit und verbindet die einzelnen Komponenten miteinander.  
Zu den wesentlichen Komponenten gehören:
| Komponente     | Modell / Ausführung | Funktion     |
| :---        |    :----:   |          ---: |
| Kiste     | OSB-Holzplatten       | Gehäuse und Handauflage   |
| Kamera   | Logitech BRIO 4K Ultra HD Webcam        | Aufnahme der Hand      |
| Anwesenheitssensor  | LD2410S        | Erkennung einer Hand bzw. Anwesenheit      |
| Recheneinheit  | NVIDIA Jetson        | Verbindung und Steuerung der Hard- und Software      |
| Beleuchtung  | 12-V-LED-Stripes        | Gleichmäßige Beleuchtung der Hand      |
| LED-Steuerung  | D4184-MOSFET-Modul mit Optokoppler        | Schalten bzw. Steuern der Beleuchtung      |
| Stromversorgung Beleuchtung  | externes 12-V-Netzteil        | Versorgung der LED-Stripes      |
| UART-USB-Adapter  | 3,3-V-UART auf USB        | Verbindung des LD2410S mit dem Jetson      |

## 3.2 Aufbau der Kiste
Die Kiste wurde aus OSB-Holzplatten gefertigt und bildet das Grundgerüst der Installation. Sie ist auf einem Ständer befestigt, sodass sich die Öffnung zur Handauflage auf einer für die Benutzung geeigneten Höhe befindet.  
Die Konstruktion besitzt eine vordere Öffnung, durch die die teilnehmende Person ihre Hand in die Kiste legt. Im oberen Bereich befindet sich die Kamera, die von oben auf die Hand gerichtet ist. Im Inneren befinden sich außerdem der Anwesenheitssensor und die LED-Beleuchtung.  
Auf der Rückseite der Kiste befindet sich eine Metallplatte, an der der NVIDIA Jetson befestigt ist. Dadurch sind die Anschlüsse des Jetson von der Rückseite aus zugänglich.  

<img width="390" height="500" alt="Jetson Komplett Verkabelt Frontal" src="https://github.com/user-attachments/assets/0403fdb0-ec47-432f-8beb-c40e189f178a" />

## 3.3 Kamera
Als Kamera wird eine **Logitech BRIO 4K Ultra HD Webcam** verwendet. Sie nimmt die Hand von oben auf und ist dafür an der oberen Platte der Kiste angebracht.
Die Kamera befindet sich in einer speziell dafür vorgesehenen Halterung. Diese besitzt eine Aussparung für die Kameralinse sowie eine Durchführung für das Kamerakabel. Die Konstruktion ermöglicht es, die Kamera bei Bedarf, ohne eine Demontage der gesamten Kiste herauszunehmen.  
Die Kamera wird über USB mit dem NVIDIA Jetson verbunden.  
### Kameraeinstellungen
Für die Konfiguration der Kamera kann **Logi Tune** verwendet werden. Für das Projekt war insbesondere die Einstellung des Autofokus relevant. Über die Software lassen sich darüber hinaus weitere Kameraeinstellungen verändern, die für den bisherigen Aufbau jedoch eine untergeordnete Rolle spielten.  

### **!Achtung bei der Kamerahalterung**   

**Die Kamera ist nicht fest mit ihrer Halterung verschraubt.** Sie liegt locker in der vorgesehenen Aussparung und wird im aktuellen Aufbau hauptsächlich durch ihre Position und das angeschlossene Kabel gehalten.  
Beim Einsetzen und Herausnehmen der Kamera sowie bei Arbeiten durch die vordere oder hintere Öffnung der Kiste ist deshalb besondere Vorsicht erforderlich. Wird die Kamera versehentlich aus ihrer Position bewegt, kann sie aus der Halterung herausfallen.

<img width="318" height="628" alt="Kameraposition" src="https://github.com/user-attachments/assets/c6bb389d-ea67-4a94-b372-4e1ce2577d3f" /> 
<img width="318" height="628" alt="Kamera Anschluss" src="https://github.com/user-attachments/assets/a13811f7-e850-437e-ac81-1aa552f518da" />


## 3.4 Anwesenheitssensor LD2410S
Zur Erkennung der Anwesenheit der Person wird ein **LD2410S** verwendet. Der Sensor wird über eine UART-Verbindung mit dem NVIDIA Jetson verbunden.

<img width="424" height="576" alt="Sensor_Beschirftung jpg" src="https://github.com/user-attachments/assets/b2be3304-af68-4bb6-a11d-df667a18b22c" /> 
<img width="304" height="572" alt="Sensor_Farben_zuordnen jpg" src="https://github.com/user-attachments/assets/b36c5134-db59-426d-acbc-853ee3a13e99" /> <br>

Der Sensor besitzt die Anschlüsse:  
- VCC
- GND 
- TX 
- RX

Für die Verbindung mit dem Jetson wird ein **UART-USB-Adapter** verwendet. Die Verkabelung erfolgt entsprechend der gekennzeichneten Anschlüsse des Sensors und des Adapters. Dabei ist insbesondere darauf zu achten, dass die Sende- und Empfangsleitungen korrekt zugeordnet werden.
| LD2410S     | UART-USB-Adapter | Kabelfarben     |
| :---        |    :----:   |          ---: |
| VCC     | 3V3       | Schwarz   |
| GND     | GND       | Weiß   |
| TX     | RX       | Beige   |
| RX     | TX       | Violett   |

Der UART-USB-Adapter wird anschließend mit einem USB-Port des NVIDIA Jetson verbunden  

<img width="488" height="223" alt="Beschriftung_USB_Schnittstelle Scanner jpg" src="https://github.com/user-attachments/assets/a5f07d09-0a55-4f5e-b9f8-e7bcf9d9c724" />

### Befestigung des Sensors
Der LD2410S befindet sich innerhalb einer Metallhalterung. Für die Montage wurden die einzelnen Kabel zunächst durch die dafür vorgesehene Öffnung der Halterung geführt und anschließend wieder mit den entsprechenden Anschlüssen des Sensors verbunden.  
Beim Ausbau des Sensors sollte entsprechend in umgekehrter Reihenfolge vorgegangen werden.  
Die Metallhalterung wurde ursprünglich nicht nur zur Befestigung des Sensors vorgesehen. Durch das umgebende Metall sollte zusätzlich versucht werden, den **Erfassungsbereich des Sensors räumlich einzuschränken**. Ziel war es, die Erkennung möglichst auf den relevanten Bereich innerhalb der Installation auf eine Person zu begrenzen und unerwünschte Erkennungen außerhalb dieses Bereichs zu reduzieren.  
In den durchgeführten Tests konnte der Erfassungsbereich des Sensors durch die Metallhalterung jedoch **nicht ausreichend eingegrenzt werden**. Die Halterung erfüllt daher im aktuellen Aufbau hauptsächlich eine mechanische Funktion und sollte nicht als zuverlässige Abschirmung des Sensors betrachtet werden.
Weitere Informationen zur Konfiguration und Funktionsweise des LD2410S werden in einer separaten, sensorspezifischen Dokumentation beschrieben.  

<img width="278" height="498" alt="SeatSensor_Halterung jpg" src="https://github.com/user-attachments/assets/cca7c2f9-ed8d-4014-bc70-60d868a35b26" />

## 3.5 Beleuchtung
Für die Beleuchtung des Innenraums werden **12-V-LED-Stripes** verwendet. Sie sorgen dafür, dass die in die Kiste gelegte Hand für die Kamera ausreichend und möglichst gleichmäßig beleuchtet wird.  
Die LED-Stripes sind aktuell mit doppelseitigem Klebeband an der beweglichen Platte innerhalb der Kiste befestigt. Dadurch kann die Position der Beleuchtung gemeinsam mit der Platte angepasst werden.  

<img width="740" height="469" alt="Beleuchtung jpg" src="https://github.com/user-attachments/assets/44d3a550-df1d-4a8f-8455-3dfba3d977e7" />

Die Stromversorgung der LED-Stripes erfolgt derzeit über ein **externes 12-V-Netzteil**.  
<img width="600" height="450" alt="Stromversorgung LED" src="https://github.com/user-attachments/assets/3193a20c-92a7-442f-bf29-46f63a93a240" />  

### Steuerung der Beleuchtung
Zwischen der Beleuchtung und dem NVIDIA Jetson befindet sich eine Schaltung auf Basis eines **D4184-MOSFET-Moduls mit Optokoppler**. Über diese Schaltung kann der Stromkreis der LED-Beleuchtung elektronisch geschaltet beziehungsweise gesteuert werden.

<img width="600" height="450" alt="D4181 Control Module" src="https://github.com/user-attachments/assets/c4d01ab1-1eba-4290-802b-bb52847c1e44" />  

Das Steuersignal wird über die **GPIO-Pins des NVIDIA Jetson** ausgegeben. Dadurch kann die Software die Beleuchtung ein- und ausschalten beziehungsweise – abhängig von der verwendeten Ansteuerung – über ein PWM-Signal steuern.  
Für die Verkabelung wurden ein **rotes und ein braunes GPIO-Kabel** verwendet. Die Kennzeichnungen **R** und **B** müssen beim Anschließen beachtet werden, damit die Leitungen wieder den vorgesehenen Anschlüssen zugeordnet werden.  

<img width="391" height="877" alt="GPIO_Pins_ausführlich" src="https://github.com/user-attachments/assets/dfcb6939-1f12-4e34-a6fe-4b7bbab1bf6b" /> 
<img width="464" height="618" alt="GPIO_Pins_Beleuchtung jpg" src="https://github.com/user-attachments/assets/a673af11-06dc-49b1-b069-5594216b0bf7" />

### **!Achtung bei der GPIO-Verkabelung!**  

**Beim Anschließen der GPIO-Kabel ist besondere Vorsicht erforderlich**. Vor dem Anschließen muss überprüft werden, welche Pins für GND (Ground) und welche für die Signal- bzw. Spannungsleitungen vorgesehen sind.  
Wird eine Signal- oder Spannungsleitung versehentlich mit einem dafür nicht vorgesehenen GND-Pin verbunden oder werden die Pins anderweitig falsch belegt, kann es zu einem Kurzschluss und zur **Beschädigung des angeschlossenen Moduls oder weiterer Hardware** kommen.  
Daher gilt:  
- Vor dem Anschließen immer die Pinbelegung überprüfen.
- Die vorhandenen Markierungen **R (Rot)** und **B (Braun)** beachten
- Bei Unsicherheit die vorhandenen Fotos und das Anschlussdiagramm als Referenz verwenden
- Kabel nicht bei eingeschalteter Stromversorgung umstecken  

## 3.6 NVIDIA Jetson
Der **NVIDIA Jetson** bildet die zentrale Recheneinheit der Installation. Er ist an einer Metallplatte auf der Rückseite der Kiste befestigt und stellt die Verbindung zwischen der Hardware in der Kiste und der verwendeten Software her.  
Die Befestigung des Jetson an der Metallplatte erfolgt mit **herkömmlichen Kreuzschlitzschrauben**. Dadurch kann der Jetson bei Bedarf mit einem passenden Kreuzschlitzschraubendreher von der Metallplatte gelöst und wieder befestigt werden.  
Am Jetson werden aktuell unter anderem folgende Anschlüsse verwendet:  
- USB: Logitech BRIO 4K Webcam (Kamera)
- USB: UART-USB-Adapter des LD2410S (Seat Sensor)
- GPIO: Steuerung der LED-Beleuchtung (Beleuchtung)
- Ethernet: Netzwerkverbindung
- Stromversorgung: Versorgung des Jetson

Die Netzwerkverbindung erfolgt über ein Ethernet-Kabel. Dieses ist im Aufbau von außen zugänglich und dient dazu, den Jetson in das benötigte Netzwerk einzubinden.

<img width="300" height="400" alt="Jetson mit Kabel Seitlich" src="https://github.com/user-attachments/assets/5f3b5e12-764f-4a78-822b-56dc4eadaa01" /> 
<img width="300" height="400" alt="Jetson mit Kabel Frontal" src="https://github.com/user-attachments/assets/0dcdc56d-6f8a-4eee-9a27-eb48d12d001c" /> 
<img width="309" height="403" alt="Jetson ohne Kabel" src="https://github.com/user-attachments/assets/8978e828-93be-4c5e-9f6a-18e4d952f8fb" />

## 3.7 Aufbau- und Anschlussreihenfolge
Beim Aufbau der Installation sollte eine feste Reihenfolge eingehalten werden. Insbesondere die Stromversorgung des NVIDIA Jetson sollte erst hergestellt werden, nachdem die übrigen Komponenten aufgebaut und angeschlossen wurden.  
### 1. Kamera einsetzen
Zunächst wird die **Logitech BRIO 4K** in die dafür vorgesehene Kamerahalterung eingesetzt.  
Dabei ist darauf zu achten, dass die Kamera nur locker in ihrer Halterung liegt und nicht verschraubt ist. Beim weiteren Aufbau sollte daher vorsichtig gearbeitet werden, damit sie nicht aus der Halterung fällt.  
### 2. Stein-Aufbau aufsetzen und Kiste ausrichten
Anschließend wird der **Stein-Aufbau auf die Kiste gesetzt**.  
Die Position der Kiste sollte danach so angepasst werden, dass die vorgesehenen Öffnungen des Stein-Aufbaus und der Kiste korrekt zueinander ausgerichtet sind. Insbesondere die Öffnung für die Hand muss frei zugänglich sein.  
### 3. Platte mit Kamera und Beleuchtung einsetzen
Nachdem die Kiste ausgerichtet wurde, wird die **Platte mit der Kamera und der daran befestigten LED-Beleuchtung** in die Kiste eingeschoben.  
Auf der Rückseite befinden sich zwei weiche Polsterungen, gegen die die Platte geschoben werden kann. Die Platte sollte **bis ganz nach hinten** eingeschoben werden. Dies ist insbesondere für die korrekte Positionierung der Kamera notwendig, da deren Position auf diesen Abstand zur Hand ausgelegt ist.  
Nach dem Einschieben sollte kontrolliert werden, ob die Kamera weiterhin korrekt in ihrer Halterung sitzt und durch die vorgesehene Öffnung auf den Bereich für die Hand ausgerichtet ist.  
### 4. Sensor über UART-USB anschließen
Als Nächstes wird der **UART-USB-Adapter des LD2410S-Sensors** mit dem NVIDIA Jetson verbunden.  
Falls Sensor und UART-USB-Adapter zuvor voneinander getrennt wurden, muss zunächst die korrekte Verkabelung zwischen Sensor und Adapter hergestellt werden:
| LD2410S     | UART-USB-Adapter |
| :---        |    :----:   |
| VCC     | 3V3       |
| GND     | GND       |
| TX     | RX       |
| RX     | TX       |

Anschließend wird der UART-USB-Adapter mit einem USB-Port des Jetson verbunden.
### 5. GPIO-Pins der Beleuchtung anschließen
Falls die GPIO-Kabel der Beleuchtung vom Jetson getrennt wurden, werden diese nun wieder an den vorgesehenen GPIO-Pins angeschlossen.  
**Achtung:** Hierbei unbedingt die vorhandenen Markierungen **R (Rot)** und **B (Braun)** sowie das Anschlussbild beachten. Eine falsche Pinbelegung kann zu einem Kurzschluss und zur Beschädigung der angeschlossenen Hardware führen.  
Die GPIO-Verbindungen sollten ausschließlich hergestellt oder verändert werden, solange die Stromversorgung des Systems noch nicht angeschlossen ist.  
### 6. Netzteil der Beleuchtung anschließen
Nachdem die GPIO-Verbindung kontrolliert wurde, wird das **externe 12-V-Netzteil der LED-Beleuchtung** angeschlossen.  
Die Stromversorgung der Beleuchtung erfolgt separat von der Stromversorgung des Jetson.  
### 7. Stromversorgung des Jetson anschließen
Die Stromversorgung des NVIDIA Jetson wird **zuletzt** hergestellt.  
Dabei sollte folgende Reihenfolge eingehalten werden:  
1. **USB-C-Stecker am Jetson anschließen.**
2. **Anschließend den DC-Hohlstecker anschließen.**

Nach dem Anschließen der Stromversorgung sollte der Lüfter des Jetson anfangen, sich zu drehen. Dies ist ein gut sichtbares beziehungsweise hörbares erstes Anzeichen dafür, dass der Jetson mit Strom versorgt wird.  
**Hinweis:** Ein laufender Lüfter bestätigt zunächst die Stromversorgung des Jetson. Ob auch Kamera, Sensor, Beleuchtung und Software korrekt funktionieren, muss anschließend separat überprüft werden.  

### Kurzfassung der Reihenfolge
Kamera einsetzen → Stein-Aufbau aufsetzen und Kiste ausrichten → Platte mit Kamera und Beleuchtung bis nach hinten einschieben → UART-USB-Adapter anschließen → ggf. GPIO-Pins anschließen → Netzteil der Beleuchtung anschließen → USB-C am Jetson anschließen → DC-Hohlstecker anschließen


## 3.8. Video Anleitung


https://github.com/user-attachments/assets/c9e7374b-c03e-4818-a523-4390d217ee61



