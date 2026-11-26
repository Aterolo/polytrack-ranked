# PolyTrack Ranked Client

Unofficial single-file PolyTrack launcher.

- Embedded official PolyTrack game.
- Track-specific top-10 leaderboard request to Kodub's service.
- Import a local HTML game file (up to 150 MB), saved in browser IndexedDB.
- Watch handoff to PolyTrack's native replay viewer.

Open `index.html` locally or enable GitHub Pages with GitHub Actions. Live leaderboard requests from a standalone file may be blocked by browser CORS policy. The client never invents scores. Actual replay playback uses PolyTrack's own Watch feature; this launcher does not recreate the game's replay engine.

PolyTrack is made by Kodub. Unofficial fan project.