# Leyla.Space — SITE 1101 Personal Website

A responsive, pixel-art-inspired personal portfolio built with plain HTML, CSS, and JavaScript. The Home page introduces Leyla before the space game; the mission map uses the supplied animated galaxy GIF, and the ship's interior uses the supplied control-room image. A chosen-astronaut HUD, clickable planets, draggable spaceship, and joystick-style flight pad complete the game.

- **Live website:** [Leyla.Space on GitHub Pages](https://leylammmdl09-ai.github.io/Liliya_peersonal_website/)
- **Source repository:** [leylammmdl09-ai/Liliya_peersonal_website](https://github.com/leylammmdl09-ai/Liliya_peersonal_website)

The links above are the intended submission website and repository. Confirm that the repository is public and the Pages deployment is current before submitting. If this working copy uses another Git remote, changes here do not automatically update the linked submission repository.

## Technologies

- HTML5 for the pages and accessible content
- CSS3 for the responsive layouts, visual design, and animations
- Vanilla JavaScript for the mission state, navigation HUD, and interactions
- GitHub Pages for static hosting

## Run locally

No build step or package installation is required. Python 3 must be available on the computer to run a local server. From a terminal in the project root, use the command for your operating system:

**Windows**

```powershell
py -m http.server 8000
```

**macOS/Linux**

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser on that computer.

To test from a phone or tablet on the same trusted Wi-Fi network, run `py -m http.server 8000 --bind 0.0.0.0` on Windows or `python3 -m http.server 8000 --bind 0.0.0.0` on macOS/Linux. On the mobile device, open `http://<computer-local-IP>:8000`, replacing the placeholder with the computer's local IP address. Allow access through the computer's firewall only on a trusted private network, and stop the server with Ctrl+C when finished. Alternatively, use the live GitHub Pages link above. The server command runs on the computer, not on the phone or tablet.

If Windows does not recognize `py` but Python is installed, use `python -m http.server 8000` (add `--bind 0.0.0.0` for phone/tablet testing).

## Structure

```text
.
├── index.html                 # Mission control and interactive space game
├── about.html                 # About Leyla
├── projects.html              # Project archive and video embeds
├── styles/
│   └── site.css               # Shared styles and responsive layouts
├── scripts/
│   ├── app.js                 # Saved mission state and shared player status
│   ├── game.js                # Avatar selection, clues, scoring, and victory
│   └── characters/            # Additional character-image source files
└── assets/
    └── images/                # Portrait, avatars, backgrounds, planets, and project photos
```

The site is static and uses relative asset paths, so it can be served directly by GitHub Pages from the repository root. The active astronaut selector uses the avatar files in `assets/images/`; the additional source files under `scripts/characters/` are retained separately.

The repository root also contains this `README.md` and `SITE_1101_COMPLETE_AI_DEVELOPMENT_CHAT.md`. The chat file includes recoverable dialogue and marks unavailable historical material rather than claiming an exhaustive verbatim history.

## Pages and projects

- **Home:** Leyla's profile photo and personal introduction appear above the original spaceship game. The introduction is hidden once the mission begins. The game has four clue planets, persistent credits, astronaut selection, planet-click and ship-movement controls, and a return-to-Earth victory sequence.
- **About:** Leyla's Computer Engineering education, school history, DIM result, learning experiences, interests, and activities.
- **Projects:** Three separate project cards with descriptions, provided photos/screenshots, and video links/embeds:
  1. **Logic Gates:** NOT, AND, OR, and XOR circuit demonstration, with breadboard/build photos and the project video.
  2. **Hour of Code:** Creative coding activity, with submitted session photos and video. Additional activity-specific details can be added when confirmed.
  3. **Robotics:** Robot build and block-based program images, with the supplied project video.

The project images and video links were provided for this portfolio. During the local browser check, YouTube reported that the Hour of Code video (`XfaqX0aITNU`) is unavailable. Its supplied link is preserved; replace it in `projects.html` if you have a working video URL. YouTube playback also requires an internet connection and can depend on each video's availability and embed settings.

## How to play

1. Read the introduction, inspect the glowing note, and read the briefing. Choose **LET'S FIND EARTH** to select an astronaut and begin the mission. The Home link returns to the ship and briefing.
2. Open a clue by clicking or tapping a planet, or by moving the spaceship onto it. Staying on the same planet will not reopen its clue; move away and return, or click/tap the planet again.
3. On a computer, drag the ship with a mouse, click and hold a direction on the on-screen flight pad, or use the keyboard arrow keys. On a phone or tablet, tap a planet or touch and drag the ship; press and hold an on-screen direction to keep moving. The flight pad works with a mouse or touch, so a keyboard is optional. Its center is decorative and does not move the ship.
4. The four signals are Origin (background), Academia Prime (education), Cyber-Core (skills), and Nebula-Interests (interests). Each planet awards 100 credits on its first visit; revisiting remains possible. Collect all 400 credits to unlock Earth. After the last clue closes, autopilot lands the ship and shows the victory celebration once. About and Projects remain available from the navigation throughout the mission.
5. Use **RESTART** on the map or victory screen to return to the ship with zero credits and undiscovered planets. Restart asks you to confirm.

Progress is stored under `leyla-space-mission-v1` in that browser's local storage. Your chosen astronaut is kept when you restart. Progress is per browser/device and does not automatically sync between a phone, tablet, and computer.

## Personalize

- Replace `assets/images/leyla-mammadli.jpeg` with an updated portrait if needed.
- The About page hero uses `assets/images/about-hero-background.jpg`; the four background-and-interest cards use `assets/images/about-cards-background.jpg` beneath a dark readability overlay. The “Outside the lab” card also includes the separate `assets/images/spiderman-outside-lab.jpg` image.
- The four planet thumbnails are `assets/images/planet-origin.png`, `planet-code.png`, `planet-robotics.png`, and `planet-beyond.png`. The circular Earth icon uses `assets/images/earth-icon.jpg`, enlarged to crop away its surrounding space background.
- Project photos are stored in `assets/images/logic-gates-*`, `hour-of-code-*`, and `robotics-*`. Replace these files or update their relative paths in `projects.html` to change the images.
- The page header icons and footer links lead to the GitHub repository at `https://github.com/leylammmdl09-ai/Liliya_peersonal_website`; the footer email link uses `leylammmdl09@gmail.com`.
- To replace a project video, update that project's link and iframe URL in `projects.html`.

The project intentionally uses no framework or external JavaScript dependencies. Google Fonts and the YouTube embed require an internet connection; the rest of the site runs as static files.
