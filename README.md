# Nano Arcade

Play it in a browser: https://egoalt.github.io/nn-game/

Browser game for the Nanotechnologies and Nanoelectronics final project (IST, 2026/27). Each level is built on a nanoscale effect from a different week of the course. The game runs in the browser with no install and no build step.

**Project rule: the whole game is one HTML file.** The course asks for a web link that runs in a browser without installation, so every level, every check, the code, the art and the sound go inside it. Nothing may need a second file, a package or an install. That file is `index.html`. It opens on a menu, and today it holds three levels.

## Levels

| Level | Week | Effect |
|---|---|---|
| 1. Bragg or Be Eaten | 5, photonic crystals | Bragg reflection from the guanine lattice in panther chameleon skin |
| 2. Skyrmion Hit | 3, spintronics | The skyrmion Hall effect: a skyrmion pushed by a current veers sideways |
| 3. Etch Pong | 2, nanofabrication | Etching: a plasma digs straight down, and a liquid digs in every direction |

Each level sits whole inside `index.html`, in its own `<script type="text/html">` block. The menu opens a level in a frame, so its code, styles and sound never touch another level. The comment at the top of the file says how to add a level.

`levels/chameleon.html` is level 1 on its own, from before the merge. The copy inside `index.html` is identical, and it is the one to edit from now on.

### 1. Bragg or Be Eaten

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

### 2. Skyrmion Hit

Dinis designed this level. A current pushes a skyrmion up a track toward a spinning disk, and you land it on a free spot of the rim. The skyrmion veers sideways as it moves, and small ones veer more. The game deals the size of each shot, a radius from 50 to 200 nm. You choose the start position, the sign of Q and the moment to launch. Landing on another skyrmion costs one of three lives.

Phase 1 shows the path and its angle, and marks the landing spot green when it will be free. Its first three shots are 50, 200 and 100 nm. Phase 2 hides the path, the angle and the mark, so you judge the drift from the size. Clearing phase 2 clears the level. Endless mode goes on: the disk speeds up, and from phase 3 it swings back and forth.

Keys: space to launch, left and right arrows to move the start, Q to reverse the field, S to swap in an SAF pair (two per phase), R to restart, M to mute. A mouse or a finger works too: drag along the launch line, and click or tap above it to launch.

**Physics.** The model is the one on slide 61 of the week 3 lecture. For a rigid skyrmion, the Thiele equation gives the angle between the push and the motion:

    G × v − αD·v + F = 0,   |G| = 4π|Q|,   tan θ = G/(αD) ≈ 2Δ/(αR)

The damping α = 0.3 and the wall width Δ = 5 nm are the slide's values. The angle is 33.7° for 50 nm, 18.4° for 100 nm and 9.5° for 200 nm. A core that points down has Q = −1 and veers left of the push, as on slides 53 and 61. Reversing the field flips the core, so Q = +1 and the skyrmion veers right. In a synthetic antiferromagnet (SAF) the drifts of the two layers cancel, so it goes straight. Near an edge, a soft repulsion takes the sideways speed to zero, as on the slide. Skyrmions, track and disk are drawn to one scale, with a disk radius of 1 µm.

The radius of each shot is random, with log R uniform between 50 and 200 nm. The drift goes as 1/R, so a uniform radius would deal too many large skyrmions, which all veer about the same.

The distribution of the radii, the rotation, the pinning spots, the track size and the flight time are game choices. At 100 m/s, a real skyrmion would cross the 0.72 µm track in about 7 ns.

**Extra tab: write with a laser.** This tab does not count toward clearing the level. A 532 nm laser writes a skyrmion as wide as its spot, d = λ/(2 n sin 35°). The lens on the disk is a half sphere, so a cone aimed at its center keeps its angle and the spot shrinks by n, from 464 nm in air to 192 nm under diamond. The code traces the tilted beam through the curved face with Snell's law.

Sources: T. Gomes, NN week 3 lecture, slides 53, 54, 59 and 61. A. A. Thiele, *Phys. Rev. Lett.* 30, 230 (1973), as cited on slide 61. M. Mansuripur, *Classical Optics and Its Applications*, 2nd ed., ch. 37, for the lens.

The layout uses the utility classes of Tailwind CSS 3 (MIT license). The rules this level needs are written into the file.

### 3. Etch Pong

You and a rival play Pong between two wafers. A ball that you send past the rival into the opening on the right etches your trench. A ball that the rival sends past you etches the rival's trench, on the left. A ball that lands on the chromium bounces back and etches nothing. The trench goes through a film of silicon oxide, under a chromium mask, and must stop at the silicon. The first clean trench wins the phase.

You choose what your next hit sends:

- **Dry** is a plasma. It digs 44 nm straight down, but only in the strip where the ball lands. It etches silicon about twice as fast as oxide.
- **Wet** is buffered HF. It digs 20 nm in every direction, in the whole trench. It does not etch silicon.

A wafer is ruined when the undercut passes its limit, or when more than 5 nm of silicon is lost. Three ruined wafers lose the match. The way to win is to start dry, and to go wet when the oxide left is no more than the undercut you may still make.

Phase 1 (136 nm of oxide, 100 nm of undercut allowed) says which etch to use. Phase 2 (140 nm and 60 nm) does not, and the depth for the change is different. Clearing phase 2 clears the level. In endless mode the film, the width and the limit are drawn at random for each match, and the rival gets better. The browser's local storage keeps your best run.

**Sound and art.** The song, the effects and all the drawing are made live in code, as in the other levels.

Keys: up and down arrows (or W and S) or the mouse to move, 1 for dry, 2 for wet, space or a click to change between them, P to pause, R to restart, M to mute.

**Physics.** The wafer is a grid of 2 nm squares, and each ball removes squares by the rates of Williams, Gupta and Wasilik:

    h = R t,   u = (1 − A) h,   S = R_oxide / R_Si

| Rate (nm/min) | Thermal oxide | (100) silicon | Evaporated Cr |
|---|---|---|---|
| Dry, CF₄ + O₂ plasma | 44 | 95 | under 1.3 |
| Wet, 5:1 buffered HF | 100 | 0 | 0 |

A dry ball is 1 min of plasma and a wet ball is 12 s of HF. The anisotropy is A = 1 for dry and A = 0 for wet. These are the ideal cases of slide 35, because the paper gives no anisotropy. The game takes the chromium rate as zero.

The paddles, the bouncing balls, the dose of a ball and the limits are game choices. Real ions do not bounce, and a real plasma etches the whole trench at once.

Sources: M. Piccardo, NN week 2 lecture, slides 35 and 36. K. R. Williams, K. Gupta and M. Wasilik, *J. Microelectromech. Syst.* 12, 761 (2003), tables II, III and V.

## Run it locally

Open `index.html` in a browser. The fonts load from Google Fonts. Without a network connection the page uses system fonts instead and still plays.

To serve the folder instead:

    python3 -m http.server 8095

then open http://localhost:8095.

## Checks

Each level's panel has a **Model check** section. It runs on the game's own code each time the level loads, so it needs nothing but the browser, and it marks each check PASS or FAIL.

Level 1 checks three known limits:

- the shortest wavelength over all directions sits at the W point of the Brillouin zone, λ/(n_eff a) = 2/√5;
- the longest sits at the L point, λ/(n_eff a) = 2/√3;
- the median wavelength rises with a over the whole range, so every leaf color has one matching lattice.

Below that, it shows the game's CIE (x, y) colors next to seven points read from the paper's Fig. 1b (each about ±0.02), with a swatch of each color and the gap. The gaps are printed for comparison and never fail the check.

Level 2 checks seven:

- the path of a 50 nm skyrmion leaves at 34° and that of a 200 nm one at 9.5°, the lecture's values;
- a skyrmion with its core down veers left, and one with its core up veers right;
- the full dissipation term, D = 2π(R/Δ + Δ/R), changes the 50 nm angle by less than 0.5°;
- the drift is zero at the edge, and zero for Q = 0;
- for a small tilt, the glass lens moves the spot 1.52 times less than air does.

Level 3 checks seven:

- one minute of plasma removes 44 nm of oxide and leaves no undercut;
- one minute of plasma removes 95 nm of silicon, to within one 2 nm square;
- 24 s of HF digs 40 nm down and 40 nm under the mask, and it stops at silicon;
- a long wet etch, 5.8 µm deep through a 1.0 µm opening, comes out 12.6 µm wide, against the 12.5 µm on slide 36. The opening was measured on the slide's drawing;
- the same etch reaches 5.8 µm at 45° too, to within 5%.
