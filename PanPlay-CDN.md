# What is PanPlay CDN?

The PanPlay CDN is a publicly accessible multi-version instance of PanPlay. While you can easily look into the code here on GitHub, you do not have access to an interactive demo of the player. PanPlay CDN closes this gap. On [play.pangom.net](https://play.pangom.net/) you will find the project website and all versions of PanPlay (0.0.1.6 - 0.0.2.0 and later) for download. Versions older than 0.0.1.6 Freesia. Not available on the CDN!You can of course use the CDN not only for demo purposes but also for productive use.

# Data protection

When using the CDN, the legal documents linked in the interface under "About Player" apply (data protection and legal notice). No cookies are set on the `play.` subdomain. However, it is possible that when external media are retrieved by PanPlay on behalf of your client, cookies may be set on your device by the servers of these media.

# Link for/to the PanPlay CDN

To set up a link to the PanPlay CDN, simply select your medium (for example an audio stream 'webstream' or a Laut.fm/radio (`lfmstream`) and add the required URL parameters to load the player. To make it easier for you, a [generator is available on our website](https://play.pangom.net/create/).

## Audio stream (`webstream`)

You can integrate regular HTML-5 compatible audio streams (files or live streams) using the baseaudio extension. It accepts complete paths from all possible sources. You pass the path via the `webstream` parameter. If PanPlay is running on the same server as the playback source, relative paths can also be used.

The link is built like this:
| **Server-URL (Version 0.0.2.0a)**                             | **Parameter**     | **Path**                                                         |
|----------------------------------------    |----------------    |----------------------------------------------------------------    |
| `https://play.pangom.net/app/0-0-2-0a/`     | `?webstream=`        | `https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%203.mp3`     |

This leads to the following link:
`https://play.pangom.net/app/0-0-2-0a/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%203.mp3` [Open](https://play.pangom.net/app/0-0-2-0a/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%203.mp3)

_(If you do not enter a version number after 'app', on the CDN but instead enter the playback parameters directly, the current stable version will be loaded as a result. This only works with a multi-version instance - which is the CDN - but this is not part of a conventional PanPlay copy.)_

## Laut.fm radio extension "_laut_" (`lfmstream`)

![image](https://github.com/ownOnline/PanPlay/assets/166552194/6c4dd0c9-0478-418b-88d9-b6226c5c7536)

PanPlay can play Laut! You can integrate any station from the Laut.fm library using the laut extension. The laut extension also integrates the laut.fm API into the PanPlay playback page. So you can see the current song and artist (album if available), as well as a list of recent tracks, the station's broadcast schedule, and the station information. All you need is the ID of the Laut.fm station. To get this ID, go to the Laut.fm page of the station and look in the URL. The ID is simply passed to PanPlay as a parameter. Done.

The link is built like this:
| **Server-URL (Version 0.0.2.0a)**                             | **Parameter**     | **Path**                                                         |
|----------------------------------------    |----------------    |----------------------------------------------------------------    |
| `https://play.pangom.net/app/0-0-2-0a/`     | `?lfmstream=`        | `1000hits`     |

This leads to the following link:
`https://play.pangom.net/app/0-0-2-0a/?lfmstream=1000hits`
[Open](https://play.pangom.net/app/0-0-2-0a/?lfmstream=1000hits)

_(If you do not enter a version number after 'app', but instead enter the playback parameters directly, the current stable version will be loaded as a result. This only works with a multi-version instance - which is the CDN - but this is not part of a conventional PanPlay copy.)_

## Example links

| **Version** | **Example stream**                      | **Used extension** | **Link**                                                                                                                                                   |
| ----------- | --------------------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _current_   | 🎵 Pangom Sample File #1                | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%201.mp3)                  |
| _current_   | 🎵 Pangom Sample File #2                | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%202.mp3)                  |
| _current_   | 🎵 Pangom Sample File #3                | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%203.mp3)                  |
| _current_   | 🎵 Pangom Sample File #4 (Instrumental) | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%204%20(Instrumental).mp3) 
| _current_   | 🎵 Pangom Sample File #5 (Instrumental) | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Pangom%205.mp3) 
| _current_   | 🎵 Pangom Sample File "Phone Waiting Blues" (Instrumental) | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Phone%20Waiting%20Blues.mp3) 
| _current_   | 🎵 Pangom Sample File "Phone Waiting Blues DE" | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Phone%20Waiting%20Blues%20DE.mp3) 
| _current_   | 🎵 Pangom Sample File "Phone Waiting Blues DE (Alternate Short Version)" | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Phone%20Waiting%20Blues%20DE%20(Alternate%20Short%20Version).mp3) 
| _current_   | 🎵 Pangom Sample File "Phone Waiting Blues DE (Male-Guitar Alternative)" | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Phone%20Waiting%20Blues%20DE%20(Male-Guitar%20Alternative).mp3) 
| _current_   | 🎵 Pangom Sample File "Wings of Change (A Song About Butterflies)" | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20Wings%20of%20Change%20(A%20Song%20About%20Butterflies).mp3) 
| _current_   | 🎵 Pangom Sample File "You are my everything)" | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20You%20are%20my%20everything.mp3) 
| _current_   | 🎵 Pangom Sample File "You are my everything)" | baseaudio          | [Listen](https://play.pangom.net/app/?webstream=https://cdn.pangom.net/media/audio/samples/pangom/Pangom.net%20Team%20-%20You%20are%20my%20everything.wav) 
| 0.0.0.2a    | 📻 laut.fm/simulator1                   | laut               | [Listen](https://play.pangom.net/app/0-0-2-0a/?lfmstream=simulator1)                                                                                       
| 0.0.1.8     | 📻 laut.fm/simliveradio                 | laut               | [Listen](https://play.pangom.net/app/0-0-1-8/?lfmstream=simliveradio)                                                                                      
| 0.0.2.0a    | 📻 laut.fm/radiomoordorf                | laut               | [Listen](https://play.pangom.net/app/0-0-2-0a/?lfmstream=radioomoordorf)                                                                                   
| 0.0.2.0a    | 📻 laut.fm/one                          | laut               | [Listen](https://play.pangom.net/app/0-0-2-0a/?lfmstream=one)                                                                                              
| 0.0.1.6     | 📻 laut.fm/mixgiganten                  | laut               | [Listen](https://play.pangom.net/app/0-0-1-6/?lfmstream=mixgiganten)                                                                                       


[Check audio format support on w3](https://www.w3schools.com/tags/tag_audio.asp)