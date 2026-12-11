# NN videogame

Browser game for the Nanotechnologies and Nanoelectronics final project (IST, 2026/27). Each level is built on a nanoscale effect from a different week of the course. The game runs in the browser with no install and no build step.

**Project rule: the whole game is one HTML file.** The course takes a single HTML file as the project file, so every level, every check, the code, the art and the sound go inside it. Nothing may need a second file, a package or an install. Each new level merges into that file. Today the game has one level, in `levels/chameleon.html`.

## Levels

| File | Week | Effect |
|---|---|---|
| `levels/chameleon.html` | 5, photonic crystals | Bragg reflection from the guanine lattice in panther chameleon skin |

### Bragg or Be Eaten (`levels/chameleon.html`)

You play a panther chameleon. Hold space (or press and hold the screen) to swell the lattice of guanine nanocrystals in your skin, and let go to relax it. Swelling moves the reflected color toward red, and relaxing moves it toward blue. A harrier-hawk strikes on the last beat of each cycle. If the median wavelength your skin reflects is inside the window around the leaf's color at that moment, you stay hidden. Otherwise you lose one of three lives.

The title screen offers two modes. In level mode, you win by surviving 5 strikes. In endless mode, you play until you lose all three lives, and the browser's local storage keeps your best score. Both modes use the same ramp. Every 3 strikes survived, the tempo goes up 8 BPM from 90, to a cap of 196 BPM. At 130 BPM a cycle drops from 8 beats to 6. It drops to 4 beats at the first step of 160 BPM or more, which is 162 BPM. The window starts at ±25 nm and shrinks by 1 nm per strike survived, down to ±10 nm. The first two cycles are practice.

Keys: space to swell, P or Esc to pause, M to mute. On a touch screen, press and hold to swell, and tap to resume from a pause. The game also pauses when the window loses focus.

**Physics.** The skin uses the lattice from Teyssier et al. 2015: an FCC lattice of guanine spheres (d = 127.4 nm, n = 1.83) in cytoplasm (n = 1.33). The crystal domains in the skin point every way, so the paper averages the reflection over all directions. The paper computed full photonic bands. The game uses a Bragg estimate of that average instead, so it runs live. For each of 4,000 directions u spread evenly over the sphere, light meets the nearest face of the lattice's first Brillouin zone, one of the 8 {111} faces or the 6 {200} faces:

    λ(u) = max over G of 2 n_eff d_G cos θ_G,   d_111 = a/√3,   d_200 = a/2
    n_eff² = f n_g² + (1 − f) n_c²,   f = (2π/3)(d/a)³

Each direction reflects a band of width Δλ/λ ≈ |ε_G|/ε̄, from the first Fourier component of its face. The skin's spectrum is the sum over all directions. The gauge and the hit test use the median wavelength over all directions, and the panel also shows the spread from 10% to 90% of directions.

The player can tune a from 240 to 480 nm, the range of the paper's model. Targets come only from a = 254 to 402 nm, the range of the measured skin samples in the paper's Supplementary Table 1, which gives leaf colors with medians of 379 to 556 nm. The side panel shows every input and live value, the reflected spectrum against the target, and the model curve with the 12 measured samples on it. The curve is drawn in the model's own color at each a, so you can compare each sample's real skin color with the model's color at the same lattice. Screen colors come from integrating the spectrum against the CIE 1931 color-matching functions (the Wyman, Sloan and Shirley 2013 fit) and converting to sRGB. Outside 400 to 660 nm the fit drifts, so the code holds the hue of those end points there and lets only the brightness fall.

Check against the paper: the model's colors in CIE (x, y) come within 0.054 to 0.074 of the paper's Fig. 1b points from a = 240 to 435 nm (read from the figure, about ±0.02). At a = 480 nm they are 0.100 off, too red. At the small lattices of blue skin (a = 254 to 263 nm), the game draws violet where the paper's model is blue. This is the main limit of the Bragg estimate at small a. The panel's Model check reruns this comparison on every page load (see Checks below).

The speed of the hold-and-release motion is a game choice. A real chameleon takes about two minutes to change color.

**Sound.** The music and effects are synthesized live with the Web Audio API. There are no audio or image files.

Source: J. Teyssier, S. V. Saenko, D. van der Marel, M. C. Milinkovitch, "Photonic crystals cause active colour change in chameleons", *Nat. Commun.* 6, 6368 (2015), doi:10.1038/ncomms7368.

## Run it locally

Open `levels/chameleon.html` in a browser. The fonts load from Google Fonts. Without a network connection the page uses system fonts instead and still plays.

To serve the folder instead:

    python3 -m http.server 8095

then open http://localhost:8095/levels/chameleon.html.

## Checks

The panel's **Model check** section runs on the game's own code each time the page loads, so it needs nothing but the browser. It checks three known limits and marks each PASS or FAIL:

- the shortest wavelength over all directions sits at the W point of the Brillouin zone, λ/(n_eff a) = 2/√5;
- the longest sits at the L point, λ/(n_eff a) = 2/√3;
- the median wavelength rises with a over the whole range, so every leaf color has one matching lattice.

Below that, it shows the game's CIE (x, y) colors next to seven points read from the paper's Fig. 1b (each about ±0.02), with a swatch of each color and the gap. The gaps are printed for comparison and never fail the check.
