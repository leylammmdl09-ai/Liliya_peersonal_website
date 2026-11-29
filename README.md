# Leyla.Space — A Gamified Portfolio

A responsive, pixel-art-inspired space portfolio built with plain HTML, CSS, and JavaScript. The mission map uses the supplied animated galaxy GIF, the ship's interior uses the supplied control-room image, and a pixel-art Earth sits at the bottom of the map. A chosen-astronaut HUD and joystick-style flight pad complete the arcade layout.

- **Live website:** [Leyla.Space on GitHub Pages](https://leylammmdl09-ai.github.io/Liliya_peersonal_website/)
- **Source repository:** [leylammmdl09-ai/Liliya_peersonal_website](https://github.com/leylammmdl09-ai/Liliya_peersonal_website)

## Technologies

- HTML5 for the pages and accessible content
- CSS3 for the responsive layouts, visual design, and animations
- Vanilla JavaScript for the mission state, navigation HUD, and interactions
- GitHub Pages for static hosting

## Run locally

No build step or package installation is required. From the project root, start a local static web server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. Serving the site locally is recommended for browser storage and the embedded Project 1 video.

## Structure

```text
.
├── index.html                 # Mission control and interactive space game
├── about.html                 # About Leyla
├── projects.html              # Project archive and media placeholders
├── styles/
│   └── site.css               # Shared styles and responsive layouts
├── scripts/
│   ├── app.js                 # Saved mission state and shared player status
│   ├── game.js                # Avatar selection, clues, scoring, and victory
│   └── characters/            # Additional character-image source files
└── assets/
    └── images/                # Portrait, avatars, backgrounds, and planet art
```

The site is static and uses relative asset paths, so it can be served directly by GitHub Pages from the repository root.
The active astronaut selector uses the avatar files in `assets/images/`; the additional source files under `scripts/characters/` are retained separately.

## How to play

1. Select an astronaut when prompted.
2. Click the glowing note in the ship to read the mission briefing. The Home link returns you to the ship so you can reopen the note.
3. Start the mission and click a planet icon or drag the spaceship over it to open its clue. Remaining over a planet will not reopen its clue after closing; move away and return, or click its icon again. Origin shares Leyla's background; Academia Prime covers her education; Cyber-Core highlights her technical abilities; Nebula-Interests shares her personal interests. The credits tracker appears in the galaxy view after the mission starts. After discovery, the `(!)` changes to a check mark.
4. Drag the spaceship directly, use the on-screen directional pad, or press the keyboard arrow keys to fly; planet clues open when the ship moves onto them. Hold a directional button to keep moving; the ship stays inside the map. The center of the directional pad is decorative.
5. Each planet awards 100 credits on its first visit only. Collect all 400 credits to unlock Earth; after the final clue closes, autopilot flies the spaceship to Earth and triggers the victory celebration once. The landing is saved: returning to the map keeps the ship at Earth, where you can move it manually without replaying the celebration. About and Projects are always accessible from the navigation. Use **RESTART** on the map (or victory screen) to return to the ship with zero credits and undiscovered planets.

Progress is stored under `leyla-space-mission-v1` in the browser's local storage. Your chosen astronaut is kept when you restart.

## Personalize

- Replace `assets/images/leyla-mammadli.jpeg` with an updated portrait if needed.
- The About page hero uses `assets/images/about-hero-background.jpg`; the four “Getting to know Leyla” cards use `assets/images/about-cards-background.jpg` beneath a dark readability overlay. The “Outside the lab” card also includes the separate `assets/images/spiderman-outside-lab.jpg` image.
- The four planet thumbnails are `assets/images/planet-origin.png`, `planet-code.png`, `planet-robotics.png`, and `planet-beyond.png`. The circular Earth icon uses `assets/images/earth-icon.jpg`, enlarged to crop away its surrounding space background.
- Add verified project copy, Hour of Code screenshots, robotics photos, and additional activities where the current labeled placeholders appear.
- Projects 2 and 3 include labeled video placeholders; replace each placeholder in `projects.html` with its project video embed when the video is ready. The Project 1 gate illustration is CSS artwork, and its demonstration is linked and embedded on the Projects page.
- The page header icons and footer links lead to the GitHub repository at `https://github.com/leylammmdl09-ai/Liliya_peersonal_website`; the footer email link uses `leylammmdl09@gmail.com`.
- Update the embedded YouTube video and its link in `projects.html` and the Origin clue in `scripts/game.js` if the project demonstration changes.

The project intentionally uses no framework or external JavaScript dependencies. Google Fonts and the YouTube embed require an internet connection; the rest of the site runs as static files.
