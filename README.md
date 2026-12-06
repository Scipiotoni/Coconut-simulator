# Coconut Simulator

A real-scale 3D browser game: you are a 24 cm coconut on a Mediterranean beach. Roll around, collect bananas, buy tools from the crab at the banana stall, and take on the 2000-platform sky climb that starts on the beach and ends on the moon.

Everything runs in one page (`index.html`) plus the music (`coconut_song.mp3`). Three.js and the fonts load from public CDNs, so there is nothing to build or install.

## Put it on GitHub Pages

1. Create a new repository on GitHub (public).
2. **Add file → Upload files**, drag in `index.html`, `coconut_song.mp3` and this `README.md`, then **Commit changes**.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

Keep both files in the same folder: the page loads the song by its file name.

## Playing on a phone

- **Roll** with the joystick: put your thumb anywhere in the bottom-left corner and push. A small push creeps, a full push rolls at top speed.
- **Look around** by dragging anywhere else on the screen. **Jump** is the round button on the right.
- **Full screen**: tapping Play goes full screen, which hides the address bar. The square button under Menu switches it on and off. iPhone Safari does not let web pages go full screen, so the button is hidden there.
- Phones use lighter graphics than computers. If a phone still draws the beach as a white screen, the game notices and switches to simple graphics by itself.

## Multiplayer

Everyone who opens the site shares one beach. Outside Claude the game talks through a free public MQTT broker over secure websockets (`broker.emqx.io`, with `broker.hivemq.com` as a fallback), the same approach as Jackpot Tycoon. There are no accounts or servers to run.

- Other coconuts show up with their names, and the boxing glove knocks them back.
- Public brokers are open to anyone: names, positions and scores are public, and the brokers promise no uptime.
- Some school or office networks block the broker ports (8084 and 8884). Then you play alone until you are on another network.
- To use your own broker, add `?mqtt=wss://your-broker/mqtt` to the page address.

Inside Claude (the artifact version) the game uses Claude's own live room and database instead. The two versions have separate beaches and separate leaderboards.

## Leaderboard and progress

- **Leaderboard** (Esc → Leaderboard): everyone ranked by the highest sky-climb platform they reached, then by the fastest time to the top. Scores are kept on the broker, so they stay when players leave.
- **Your name**: Esc → Settings → Your name. It shows above your coconut and on the leaderboard.
- **Teleport**: once you reach platform 2000, Esc → Sky climb lets you teleport to any checkpoint. Teleport runs never change your saved checkpoint or your leaderboard time. Reaching the top also frees the mouse; click the beach to look around again.
- **Progress** is saved in your browser: bananas, bought tools, life goals, generation, sky-climb checkpoint and best, golden coconut, and settings. It stays as long as you use the same browser and don't clear the site's data.
