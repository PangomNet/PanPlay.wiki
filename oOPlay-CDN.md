# What is oOPlay CDN?
oOPlay CDN is a publicly accessible instance of oOPlay. While you can easily look into the code here on GitHub, you do not have access to an interactive demo of the player. oOPlay CDN closes this gap. On [oop.ownonline.eu](https://oop.ownonline.eu/) you will find the project website and all versions of oOPlay (0.0.0.2 - 0.0.1.4 and later) for download. You can of course use the CDN not only for demo purposes but also for productive use.

# Data protection
When using the CDN, the legal documents linked in the interface under "About oOPlayer" apply (data protection and legal notice). No cookies are set on the oOP subdomain. However, it is possible that when external media are retrieved by oOPlayer on behalf of your client, cookies may be set on your device by the servers of these media.

# Link for/to the oOPlay CDN
To set up a link to the oOPlay CDN, simply select your medium (for example an audio stream 'webstream' or a Laut.fm/radio (`lfmstream`) and add the required URL parameters to load the player.

## Audio stream (`webstream`)
You can integrate regular HTML-5 compatible audio streams (files or live streams) using the baseaudio extension. It accepts complete paths from all possible sources. You pass the path via the `webstream` parameter. If oOPlay is running on the same server as the playback source, relative paths can also be used.

The link is built like this:
| **Server-URL (Version 0-0-1-3)**                         	| **Parameter** 	| **Path**                                                     	|
|----------------------------------------	|----------------	|----------------------------------------------------------------	|
| `https://oop.ownonline.eu/play/0-0-1-3/` 	| `?webstream=`    	| `../../samples/This is a freakin' Sample.mp3` 	|

This leads to the following link:
`https://oop.ownonline.eu/play/0-0-1-3/?webstream=../../samples/This is a freakin' Sample.mp3` [Open](https://oop.ownonline.eu/play/0-0-1-3/?webstream=../../samples/This%20is%20a%20freakin%27%20Sample.mp3)

_(If you do not enter a version number after 'play', but instead enter the playback parameters directly, the current stable version will be loaded as a result.)_

## Laut.fm radio extension "_laut_" (`lfmstream`)
![image](https://github.com/ownOnline/oOPlay/assets/166552194/6c4dd0c9-0478-418b-88d9-b6226c5c7536)

oOPlay can play laut! You can integrate any station from the Laut.fm library using the laut extension. The laut extension also integrates the laut.fm API into the oOPlay playback page. So you can see the current song and artist (album if available), as well as a list of recent tracks, the station's broadcast schedule, and the station information. All you need is the ID of the Laut.fm station. To get this ID, go to the Laut.fm page of the station and look in the URL. The ID is simply passed to oOPlay as a parameter. Done.

The link is built like this:
| **Server-URL (Version 0-0-1-3)**                         	| **Parameter** 	| **Path**                                                     	|
|----------------------------------------	|----------------	|----------------------------------------------------------------	|
| `https://oop.ownonline.eu/play/0-0-1-3/` 	| `?lfmstream=`    	| `1000hits` 	|

This leads to the following link:
`https://oop.ownonline.eu/play/0-0-1-3/?lfmstream=1000hits`
[Open](https://oop.ownonline.eu/play/0-0-1-3/?lfmstream=1000hits)

_(If you do not enter a version number after 'play', but instead enter the playback parameters directly, the current stable version will be loaded as a result.)_

## Example links

| **Version** 	| **Example stream**                   	| **Used extension** 	| **Link** 	|
|-------------	|--------------------------------------	|--------------------------	|----------	|
| 0.0.0.2     	| 📻 laut.fm/simulator1                 	| laut                     	| [Listen](https://oop.ownonline.eu/play/0-0-0-2/?lfmstream=simulator1)     	|
| 0.0.1.0     	| 📻 laut.fm/simliveradio                               	| laut                     	| [Listen](https://oop.ownonline.eu/play/0-0-1-0/?lfmstream=simliveradio)     	|
| 0.0.1.1     	| 📻 NPO Radio2 (NL) Basic HTML5-Stream 	| baseaduio                	| [Listen]()     	|
| 0.0.1.2     	| 📻 laut.fm/radiomoordorf                               	| laut                     	| [Listen](https://oop.ownonline.eu/play/0-0-1-2/?lfmstream=radioomoordorf)     	|
| 0.0.1.3     	| 📻 laut.fm/one                               	| laut                     	| [Listen](https://oop.ownonline.eu/play/0-0-1-3/?lfmstream=one)     	|
| 0.0.1.4     	| 📻 laut.fm/mixgiganten                               	| laut                     	| [Listen](https://oop.ownonline.eu/play/0-0-1-4/?lfmstream=mixgiganten)     	|