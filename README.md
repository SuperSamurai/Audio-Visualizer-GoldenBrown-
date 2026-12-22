# Golden Brown Audio Visualizer
 
A single-page audio visualizer built with HTML, CSS, JavaScript and the Web Audio API. A glowing wave moves with your music, with two themes to choose from.
 
## Features
 
- **Night theme (default):** black fading to deep blue, with a white wave
<img width="1535" height="688" alt="Screenshot 2026-12-22 213854" src="https://github.com/user-attachments/assets/faec9225-7016-4c8c-b353-d83996ba09e7" />
- **Golden Brown theme:** a blurred knight among flowers, with a gold wave
- Plays audio files from your own device; nothing is uploaded
<img width="1535" height="683" alt="Screenshot 2026-12-22 213908" src="https://github.com/user-attachments/assets/19d16aa7-a60d-41d4-b820-c1ed9d690eb0" />
 
## How to run
 
1. Download or clone this repository.
2. Open `golden-brown-wave.html` in a modern browser such as Chrome, Edge or Firefox.
 
No installation or server is needed.
 
## How to use
 
- **Play any song:** click **Choose File**, pick an audio file, then press play.
- **Play Golden Brown:** click **Golden Brown** and select your copy of the song. The theme changes and the song starts.
- **Return to the night theme:** click **Back to night**. This also pauses the audio.
 
The song is not included in this repository. You need your own copy, and you'll be asked to select it again after reloading the page.
 
## How it works
 
An `AnalyserNode` reads the frequencies of the playing audio. They are split into five bands, from low to high, and each band drives its own sine ripple. The ripples are added together and drawn on a `<canvas>` with a layered glow.
 
## Customizing
 
All edits are made in `index.html`.
 
| To change | Edit |
| --- | --- |
| Wave height | `0.09` in the `Math.sin` line |
| Wave colors | the `layers` list |
| Background blur and brightness | `filter` in the `#bg` style |
| Night theme colors | `radial-gradient` in the `#night` style |
 
## Troubleshooting
 
If a WAV file won't play, re-export it as 16-bit PCM or convert it to MP3.
 
