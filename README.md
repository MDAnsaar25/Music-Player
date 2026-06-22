# Music Player

A responsive, lightweight music player for playing local audio tracks with a clean and simple UI.

## Features
- **Playback Controls**: Play, pause, skip forward, skip backward
- **Playlist Support**: Add and switch between multiple tracks
- **Progress Bar**: Seek through songs with a clickable progress bar
- **Volume Control**: Adjust volume with a slider
- **Responsive UI**: Works on desktop and mobile screens
- **Track Info**: Displays song title, artist, and album art

## Tech Stack
- **Frontend**: HTML5, CSS3, JavaScript
- **Audio API**: HTML5 Audio API
- **No frameworks required** – vanilla JS for fast load times

## Project Structuremusic-player/
│
├── index.html       # Main HTML file
├── style.css        # Styling and responsive layout
├── script.js        # Player logic and controls
├── /assets          # Album art and icons
└── /songs           # Place your .mp3 files herejavascript
## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/music-player.git
cd music-player2. Add your music
Drop .mp3 files into the /songs folder and update songs array in script.js:jsconst songs = [
  { title: "Song Title", artist: "Artist Name", src: "songs/song.mp3", cover: "assets/cover.jpg" }
];3. Run it
Just open index.html in your browser. No build step or server required.For a better experience, use Live Server in VS Code or run:bashpython -m http.server 8000Then visit http://localhost:8000Screenshots
Add screenshots of your player UI here after you run it.Future Improvements
Shuffle and repeat modesDark/light theme toggleKeyboard shortcutsPlaylist import/export with .m3u filesAudio visualizerContributing
Pull requests are welcome. For major changes, open an issue first to discuss what you’d like to change.License
MIT License – feel free to use and modify this project.Built with HTML, CSS, and vanilla JavaScript 🎵
