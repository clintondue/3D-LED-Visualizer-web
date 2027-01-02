# StageWall Previz

**A 3D previsualizer for LED video screens, right in your web browser.**
Build a stage out of LED screens, put your content on them, and play through the show before you load in.

**Open it:** <https://clintondue.github.io/3D-LED-Visualizer-web/> · also at <https://3d-led-visualizer-web.vercel.app>

Nothing to install. It runs in Chrome, Edge, Firefox and Safari on a computer or tablet. Your media stays on your own device and is never uploaded.

StageWall Previz by Clinton Due.

---

## What it does

### Screens
- Add **Flat, Curved, Column, Floor, Ribbon, Arc 180°, Cylinder and Ceiling** screens.
- Set the panel count, the panel size and the pixel pitch. The pitches are **P1.95, P2.9 (2.97 mm), P3.9 (3.91 mm) and P4.6 (4.63 mm)**.
- Curved screens can take several curve points.
- Move and rotate each screen in metres and degrees, with the gizmo or by typing values.
- Select several screens to move, turn, align, space and size them together.
- Every number box takes a sum, such as `500*18` or `12/2+0.5`.
- Screen sizes are shared by every scenario. Adding or deleting a screen changes every scenario.
- The bottom bar shows totals for screens, panels, pixels, area, power (max and average) and weight.
- **Stage Report (PDF)** lists the screens, sizes, pixels, weight and power for a client or a rigging crew.

### Content
- Each screen can show its own image or video, a test pattern, colour bars, a hue sweep, rings, black, or a **text crawl** with your own text on a transparent background.
- **Layers:** stack several pieces of content on one screen. Each layer has its own opacity, blending, size and position, rotation, crop, masks, start and end, fades and keyframes.
- To load media onto a screen, double-click it in the 3D view, drop a file onto it, or use **Load media for this screen**.
- A video's own audio appears as a WAV row under that video on the timeline.
- Download a screen's media or the current frame. MOV files download as MP4, and audio downloads as WAV.

### Scenarios and timeline
- Make as many scenarios (cues) as you need. Double-click a name to rename it.
- **Go** starts a scenario from the beginning with a crossfade, and you choose how long the crossfade lasts.
- At the end, a scenario can **loop**, or **play once** and then stop or jump to another scenario. Play once holds the last frame.
- Each scenario has a timeline with in and out points, a track for every screen and its layers, and one audio track. Any audio you add is converted to WAV.

### Stage
- **Import OBJ File** brings in a model of your set or venue.
- **People for scale:** a standing or seated audience, with rows, seats per row, seat spacing and row spacing.
- The **LED pixel look** setting shows the panels' pixels and seams.
- **Fit view** (**F**) brings every screen into the camera.

### Saving
- **Save** (Ctrl/⌘ + S) downloads the show as a file you can name. A show with media in it is saved as one .zip with its videos, images, audio and models inside.
- **Open** loads a saved show, either a .json or a .zip, and **New** starts an empty project.
- The browser remembers the stage by itself, but not its media, so save before you close the page.

### Moving shows to and from StageWall Production
- **From Previz to Production:** save the show in Previz, then **Open** it in StageWall Production. Production makes a project folder for it and copies the media in.
- **From Production to Previz:** in Production, use **File ▸ Export for StageWall Previz…** (Cmd/Ctrl + Shift + E), then **Open** the .zip in Previz.
- Screens, scenarios, media, models, timeline and audio come through both ways. Previz has no Wall Patch, but it keeps the mapping in the file.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| 1 – 9 | Go to scenario 1 – 9 |
| I / O | Set the in / out point |
| ← / → | Step the timeline (hold Shift for bigger steps) |
| W / E | Move / rotate tool |
| F | Fit all screens in view |
| Delete | Delete the selected screen or model |
| Ctrl/⌘ + A | Select all screens |
| Esc | Clear a multi-screen selection |
| Ctrl/⌘ + Z | Undo |
| Ctrl/⌘ + Shift + Z or Ctrl/⌘ + Y | Redo |
| Ctrl/⌘ + S | Save |
| [ &nbsp; ] &nbsp; \\ | Hide or show the left panel, the right panel or the bottom panel |
| ↑ / ↓ in a number box | Change the value (hold Shift for steps of 10) |
| Enter in a number box | Work out the sum |

---

## Media that works

- **Video:** MP4, MOV and WebM, whatever your browser can play.
- **Images:** PNG, JPG, GIF and WebP.
- **Audio, converted to WAV:** MP3, M4A/AAC, WAV, AIFF, FLAC, OGG, Opus and WebM, plus the audio inside MP4/MOV videos (iPhone and ProRes MOVs included).
- **Not supported:** Dolby (AC-3 / E-AC-3) and DTS audio can't be decoded in a browser. Export the file again with AAC or PCM audio.

On iPad and iPhone, tap the page once to turn the sound on.

---

## Running it yourself

The whole app is one file, `index.html`. Its 3D view is StageWall's own engine, Ash View, which is inside the page. There is nothing to build.

- **Hosting:** put `index.html` on any static host, such as GitHub Pages, Vercel or Netlify.
- **On your own computer:** run any local web server in this folder, then open the page. For example:

  ```sh
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

---

## Related

**StageWall Production** is the desktop version for Mac and Windows. It opens and saves the same show files, and adds Wall Patch output mapping, Screen Deck control of display computers, and offline show playback. In StageWall Production, **Help ▸ Open the Web Version** opens this page.

---

Copyright 2026 Clinton Due. All rights reserved.
