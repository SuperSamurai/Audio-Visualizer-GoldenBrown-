# Golden Brown Audio Visualizer
 
A single-page audio visualizer built with HTML, CSS, JavaScript and the Web Audio API. A glowing wave moves with your music, with two themes to choose from.
  <img width="1535" height="688" alt="Screenshot 2026-12-22 213854" src="https://github.com/user-attachments/assets/cf2eee71-89bc-4f9a-befb-2a9ba87949b8" />
## Features
 
- A glowing wave that reacts to the music
- Night theme and Golden Brown theme
- Controls that hide during playback
- Song title on screen
- Drag and drop to load a song
- Looping playback
- Keyboard controls
- A hint that shows before a song is chosen
- Your audio stays on your device; nothing is uploaded
 
## How to run
 
1. Download or clone this repository.
2. Open `index.html` in a modern browser such as Chrome, Edge or Firefox.
 
No installation or server is needed.
<img width="1535" height="683" alt="Screenshot 2026-12-22 213908" src="https://github.com/user-attachments/assets/bbbd61db-fff0-493a-ac97-87c1b2d5262c" />

## How to use
 
Click **Choose File** or drop an audio file onto the page, then press play. Click **Golden Brown** to change the theme, and **Back to night** to return. No song is included.
 
| Key | Action |
| --- | --- |
| Space | Play or pause |
| Left / Right | Skip 5 seconds |
| Up / Down | Change volume |
 
## How it works
 
An `AnalyserNode` reads the frequencies of the playing audio. They are split into five bands, from low to high, and each band drives its own sine ripple. The ripples are added together and drawn on a `<canvas>` with a layered glow.
 
## Customizing
 
All edits are made in `index<img width="1535" height="688" alt="Screenshot 2026-12-22 213854" src="https://github.com/user-attachments/assets/764a205a-209f-468f-8476-fc6d6a29bdc1" />
.html`.
 
| To change | Edit |
| --- | --- |
| Wave height | `0.09` in the `Math.sin` line |
| Wave colors | the `layers` list |
| Background blur and brightness | `filter` in the `#bg` style |
| Night theme colors | `radial-gradient` in the `#night` style |
 
## Troubleshooting
 
If a WAV file won't play, re-export it as 16-bit PCM or convert it to MP3.
 
## Credits
 
Built with help from Claude.
 
