# Was ist oOPlay CDN?
oOPlay CDN ist eine öffentlich zugängliche Instanz von oOPlay. Während Sie hier auf GitHub problemlos in den Code schauen können, fehlt Ihnen Zugriff auf eine Interaktive Demo des Players. oOPlay CDN schließt diese Lücke. Auf [oop.ownonline.eu](https://oop.ownonline.eu/) finden Sie neben der Projektwebseite auf alle Versionen von oOPlay (0.0.0.2 – 0.0.1.4 und fortführend) zum Abruf. Sie können den CDN natürlich nicht nur zur Demo sondern auch für den Produktiven Einsatz benutzen.

# Datenschutz
Bei der Nutzung des CDNs gelten die in der Oberfläche unter „über oOPlayer“ verlinkten Rechtsdokumente (Datenschutz und Impressum). Auf der Subdomain für oOP werden keine Cookies gesetzt. Es ist jedoch möglich, dass beim Abruf externer Medien durch oOPlayer im Auftrag Ihres Clients Cookies durch die Server dieser Medien auf Ihrem Gerät gesetzt werden.

# Link für/auf den oOPlay CDN
Um einen Link zum oOPlay CDN aufzusetzen, wählen Sie einfach Ihr Medium (zum Beispiel einen Audiostream `webstream` oder ein Laut.fm/Radio (`lfmstream`) und ergänzen die benötigten URL-Parameter um den Player zu laden.

## Audiostream (`webstream`)
Reguläre HTML-5 kompatible Audiostreams (Dateien oder Livestreams) können Sie über die baseaudio-Erweiterung einbinden. Sie akzeptiert komplette Pfadangaben von allmöglichen Quellen. Den Pfad übergeben Sie über den Parameter `webstream`. Wird oOPlay auf dem gleichen Server ausgeführt wie die Wiedergabequelle, können auch relative Pfade verwendet werden.

Der Link ist so aufgbeaut:
| **Server-URL (auf Version 0-0-1-3)**                         	| **Parameter** 	| **Pfad**                                                     	|
|----------------------------------------	|----------------	|----------------------------------------------------------------	|
| `https://oop.ownonline.eu/play/0-0-1-3/` 	| `?webstream=`    	| `../../samples/This is a freakin' Sample.mp3` 	|

Führt also zu folgendem Link:
`https://oop.ownonline.eu/play/0-0-1-3/?webstream=../../samples/This is a freakin' Sample.mp3` [Aufrufen](https://oop.ownonline.eu/play/0-0-1-3/?webstream=../../samples/This%20is%20a%20freakin%27%20Sample.mp3)

## Laut.fm-Radio-Erweiterung "_laut_" (`lfmstream`)
oOPlay kann laut! Sie können über die laut-Erweiterung jeden Sender aus der Laut.fm-Bibliothek einbinden. Die laut-Erweiterung bindet auch die laut.fm-API in die oOPlay-Wiedergabeseite ein. So sehen Sie den Aktuellen Song und Interpret (ggf. Album falls vorhanden), sowie eine Liste mit letzten Tracks, den Sendeplan der Station, und die Senderinformationen. Alles was Sie dafür benötigen ist ID des Laut.fm-Senders. Um diese ID zu erhalten, gehen Sie auf die Laut.fm/Seite des Senders und sehen in der URL nach. Die ID wird einfach als Parameter an oOPlay übergeben. Fertig.

Der Link ist so aufgbeaut:
| **Server-URL (auf Version 0-0-1-3)**                         	| **Parameter** 	| **Pfad**                                                     	|
|----------------------------------------	|----------------	|----------------------------------------------------------------	|
| `https://oop.ownonline.eu/play/0-0-1-3/` 	| `?lfmstream=`    	| `1000hits` 	|

Führt also zu folgendem Link:
`https://oop.ownonline.eu/play/0-0-1-3/?lfmstream=1000hits` [Aufrufen](https://oop.ownonline.eu/play/0-0-1-3/?lfmstream=1000hits)

## Beispiellinks

| **Version** 	| **Beispielstream**                   	| **Genutzte Erweiterung** 	| **Link** 	|
|-------------	|--------------------------------------	|--------------------------	|----------	|
| 0.0.0.2     	| 📻 laut.fm/simulator1                 	| laut                     	| [Anhören](https://oop.ownonline.eu/play/0-0-0-2/?lfmstream=simulator1)     	|
| 0.0.1.0     	| 📻 laut.fm/simliveradio                               	| laut                     	| [Anhören](https://oop.ownonline.eu/play/0-0-1-0/?lfmstream=simliveradio)     	|
| 0.0.1.1     	| 📻 NPO Radio2 (NL) Basic HTML5-Stream 	| baseaduio                	| [Anhören]()     	|
| 0.0.1.2     	| 📻 laut.fm/radiomoordorf                               	| laut                     	| [Anhören](https://oop.ownonline.eu/play/0-0-1-2/?lfmstream=radioomoordorf)     	|
| 0.0.1.3     	| 📻 laut.fm/one                               	| laut                     	| [Anhören](https://oop.ownonline.eu/play/0-0-1-3/?lfmstream=one)     	|
| 0.0.1.4     	| 📻 laut.fm/mixgiganten                               	| laut                     	| [Anhören](https://oop.ownonline.eu/play/0-0-1-4/?lfmstream=mixgiganten)     	|