# Adithyan Rajesh Kumar — Portfolio

A minimal, hand-crafted portfolio site built with HTML, CSS and vanilla JavaScript. No frameworks, no build tools — just clean code and carefully considered design.

## Structure

```
/
├── index.html              ← Home / project grid
├── formAura.html           ← FormAura AR fitness concept
├── arGlasses.html          ← Lens for Creatives AR glasses
├── wellnessApp.html        ← Aura mental wellness app UI/UX
├── megaThew.html           ← Mega Thew brand identity
├── vrEscape.html           ← VR Escape storyboard series
├── models3d.html           ← 3D explorations (interactive viewer)
├── photography.html        ← Photography collection
├── illustrations.html      ← Illustration work
├── style.css               ← All styles
├── main.js                 ← Cursor, scroll, reveal animations
└── assets/
    ├── adithyan.jpg
    ├── formAura/
    ├── arGlasses/
    ├── wellness/
    ├── megaThew/
    ├── vrEscape/
    ├── photography/
    └── illustrations/
```

## Assets Setup

Place your images in the relevant folders under `/assets/`. See each HTML file for the expected filenames.

### formAura/
- `band-hero.jpg` — Close-up wristband glowing cyan (dark background)
- `band-multiview.jpg` — Multiple views of band (6-panel grid)
- `band-phone.jpg` — Band next to smartphone render
- `ar-glasses.jpg` — AR glasses with HUD overlay
- `sketch.jpg` — Hand-drawn AR glasses sketch with labels
- `band-solo.jpg` — Single band close-up
- `hologram.jpg` — Hologram pod projecting figure

### arGlasses/
- `glasses-3d.png` — Blender render of AR glasses floating
- `workspace-vr.png` — Virtual creative workspace screenshot
- `sketch.png` — Early concept sketch with annotations
- `glasses-side.png` — Side view render

### wellness/
- `home-screen.png` — App home screen (Home.png)
- `onboarding.png` — Onboarding screen
- `sound.png` — Sound/playlist screen
- `wireframe.jpg` — UX wireframe sketch photo

### megaThew/
- `identity.png` — Logo, business cards, stickers (Screenshot_...181643)
- `packaging.png` — Supplement container views (Screenshot_...181701)
- `merch.png` — Tote, poster, cup (Screenshot_...181712 / ...181813)

### vrEscape/
- `overload.jpg` — 1.jpg (reality overload sketch)
- `struggle.jpg` — 2.jpg (close-up eyes sketch)
- `trigger.jpg` — 3.jpg (holding VR headset sketch)
- `transition.jpg` — 4.jpg (city/nature split sketch)
- `arrival.jpg` — 5.jpg (arrival in animated world)

### photography/
- `theyyam1.jpg` — Theyyam face close-up with flames
- `theyyam2.jpg` — Theyyam seated with fire
- `theyyam3.jpg` — Theyyam with bonfire
- `drone-kerala.jpg` — Aerial rice terraces
- `drone-europe.jpg` — Aerial riverside village
- `tiger.jpg` — Bengal tiger charging
- `urban-moon.jpg` — Crescent moon cityscape

### illustrations/
- `portrait.png` — Digital portrait red background
- `anime.png` — Anime character portrait
- `autorickshaw.jpeg` — Auto-rickshaw scene
- `cottoncandy.jpeg` — Cotton candy vendor
- `lineart.jpeg` — Line art figure in real photo

### Root
- `adithyan.jpg` — Portrait photo with Sony camera

## Deploying to GitHub Pages

1. Create a new GitHub repository named `username.github.io` (or any name for project pages)
2. Upload all files maintaining the folder structure
3. Go to Settings → Pages → Source: `main` branch / `/ (root)`
4. Your site will be live at `https://username.github.io`

## Design

- **Typography**: DM Serif Display (headings) + DM Sans (body)
- **Palette**: Deep black `#0e0e0e` · Warm cream `#f0ede8` · Antique gold accent `#c8b89a`
- **Animations**: CSS intersection observer reveals, custom cursor with lag ring, smooth scroll
- **3D Viewer**: Three.js r128 (models3d.html) — drag to orbit, scroll to zoom

## License

All design work, photography, and illustrations © Adithyan Rajesh Kumar.
Code structure is free to reference and adapt.
