# 5. Interface SPI / Schnittstelle SPI

## 5.2 Connect with SPI / Verbindung mit SPI

### 5.2.1 Software speciment / Softwarespezifikation

**(EN)**<br>
The software speciment is very important, because there have information, how you connect program with hardware.<br>Please read the table below.

**(DE)**<br>
Um sicherzustellen, dass eine Verbindung zwischen Programmer und Hardware reibungslos läuft, gibt es eine Tabelle mit entsprechenden Hinweisen. Bitte lesen.

| Project / Projekt | Notes / Hinweise | Version | Programmer<br>Version |
|-------------------|------------------|---------|-----------------------|
| Licht-Signaldecoder | **(EN)** To configure values, please install<br>„PROG-2.5 public beta“, after upload settings install this version again.<br> **(DE)** Für die Konfiguration, bitte die Version<br>„PROG-2.5 public beta“ installieren, anschließend wieder diese Version. | 2.5 public beta | min. 1.0.0.1 |
| Licht-Signaldecoder | **(EN)** no connection troubles (since Programmer Version 1.0.2.0)<br> **(DE)** Keine Verbindungsschwierigkeiten (ab Programmer Version 1.0.2.0) | 2.5 beta2<br> 2.6.0<br> 2.6.1<br> 2.6.2 | min. 1.0.0.1<br> min. 1.0.0.9<br> min. 1.0.3.2<br> min. 1.0.3.3 |
| RunFlashLight-Control | - | 1.0.3<br> 1.0.4 | min. 1.0.0.1<br>min. 1.0.0.4 |
| Servo-Control-IO | - | 1.0.2 | min. 1.0.0.8 |
| Servodecoder | **(EN)** no connection troubles (since Programmer Version 1.0.2.0)<br> **(DE)** Keine Verbindungsschwierigkeiten (ab Programmer Version 1.0.2.0) | 1.0.0<br>1.0.1 | min. 1.0.1.3<br> min. 1.0.2.1 |
| LocoNet® Feedback | - | 1.0.1 | min. 1.0.2.3 |

<br>

### 5.2.2 Connect to hardware / Verbindung zur Hardware

**(EN)**<br>
After the software is uploaded to hardware, it can go off to connect.<br> Please read software speciment for your version first, for uncomlicated handling. 

**(DE)**<br>
Nachdem die Software auf die Hardware geladen wurde, kann es losgehen die Verbindung herzustellen.<br> Bitte lese davor die Softwarespezifikation zu deiner Version durch für eine 
unkomplizierten Handhabung.

<img src="https://github.com/user-attachments/assets/24ae5472-bcaa-4e60-b355-fed17267ebdc" alt="image" width="180"/>

|          |  **1**   |
|----------|----------|
| **(EN)** | Click in Menue „connections“ |
| **(DE)** | Klicke im Menue auf „Verbindungen“ |

<br>

<img src="https://github.com/user-attachments/assets/707ca9f5-c5a3-4350-b8a5-b342d12df842" alt="connect_with_spi1" width="450"/>

|          |  **1**   |  **2**   |
|----------|----------|----------|
| **(EN)** |  If you know the com-port number you can put into the field and click „add“ | Automatic search (recommends) => Click „search“ |
| **(DE)** | Wenn die COM-Port Nummer bekannt ist, kann die manuell eingeben und hinzugefügt werden | automatische Suche (empfohlen) => Klicke auf „suchen" |

<br>
<img src="https://github.com/user-attachments/assets/52fbcaf6-3701-4002-bcd1-27fa3c2b4a4f" alt="port_search_result" width="300"/>

**(EN)**<br>
If com-port found, you can chose it from the list and click „add“.<br>In case you have more than one com-port to select, please check the device manager and verify which is correct.

**(DE)**<br>
Wenn ein COM-Port gefunden wurde, kann dieser aus der Liste ausgewählt und mit „hinzufügen“ eingefügt werden.<br>Falls mehrere COM-Port in der Liste erscheinen, überprüfe im Geräte Manager, welcher der richtige ist.
