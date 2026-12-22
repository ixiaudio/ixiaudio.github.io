# Backyard / Junk – preservation notes

These browser reconstructions are independent, single-file HTML/JavaScript
applications. The original DCR movies and downloadable projectors have not
been modified or removed. The page now links to both versions.

The stage rectangles below are taken from the movies' internal Director
configuration, not from the surrounding Shockwave HTML or the Windows title
bars. Lingo was recovered from the DCRs and protected movies (the `app` or
`app.dxr` files inside the Windows ZIPs) with ProjectorRays. Graphic and sound
cast members were recovered where possible; QuickTime sound files from the
original packages were decoded and converted to embedded MP3.

| Title | Source (relative to content/) | Stage, px | Reimplemented process |
|---|---|---:|---|
| FishTank 2.0 | movies/fishtank.dcr | 640 × 480 | Per-object orbit, colour sum/gravity, rotation, skew, size and trails, original silent visual sketch; recovered logo and title. |
| StarLight | movies/maths1.dcr | 640 × 480 | Serial sprite chain, eight trigonometric equations, mouse-dependent phase and colour/reset randomisation. |
| 3D Flight | movies/3dx.dcr | 640 × 480 | 50 rotating cubes, eleven original equations, camera rotation/translation and depth fog; recovered ambient sample. |
| Cutter | download/cutter_windows.zip | 165 × 250 | Random starting position, slice duration bounds, pitch range, quantisation, parallel processes, slice count or timer; file import. |
| Layers | download/layers_windows.zip; movies/layers.dcr | 640 × 480 | Eight independent layers, horizontal position mapped to pitch, vertical drag displacement mapped to gain; original Shockwave sound bank and local sound import. |
| MicroMog | download/micromog_windows.zip | 220 × 145 | Seven keys, note rate from base and interval, delay and note count, hold; recovered flames art and QuickTime sounds. |
| Tracker | download/tracker_windows.zip | 700 × 500 | Four orthogonal colour-coded paths, X controls successive delays, Y sets playback rate; open/save paths as JSON, original sound files. |
| Grid | download/grid_windows.zip | 800 × 600 | 16 interconnected nodes, distance/attraction propagation, damped cosine movement, position-based sound rate; original QuickTime sounds. |
| Granny | movies/granny.dcr | 500 × 330 | Eight looped regions of the chosen sample; pitch and duration handles, individual gain and pan; original sound bank and optional microphone recording. |
| Pixilamp | movies/pixiboxes.dcr | 640 × 480 | Three random pixel densities, RGB bounds, frame tempo, eight alternating sound channels and three original sound banks. |
| MicSpace | movies/micspace.dcr | 640 × 480 | Four spatial sources, virtual microphone distance attenuation, record/play movement paths; recovered circular graphics and original sounds. |

## Compatibility and limits

These are translations/reconstructions, not an emulation of the Director
runtime. Exact score/sprite placement, text rendering, QuickTime rate
changes, DirectSound timing and Shockwave 3D rendering have not been compared
against a working Director 8.5 installation. Web Audio has been used instead;
browser audio requires a user gesture and the input-file decoders depend on
the browser. Granny's recorder requires microphone permission; Tracker's
new JSON format is not the legacy binary save format. Original sample banks
are preserved where recoverable; Layers uses the contemporaneous DCR bank
because the Windows movie's external references were unavailable. Space,
mouse and right-button interactions have the corresponding HTML controls.
No historical files or links have been removed.
