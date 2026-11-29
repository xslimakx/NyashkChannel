## NyashkChannel 1.0.17

- The plugin now reports its latency (3 samples, from the 2x oversampler) to the DAW. It used to report 0: against a parallel copy of the same track (a send, a parallel bus) that made a comb filter above ~7 kHz.

## NyashkChannel 1.0.16

- The spectrum on the EQ screen now shows the true level of peaks. Before, narrow peaks (a pure tone, harmonics) were drawn up to ~5 dB too low because of smoothing between neighbouring points, and up to another 1.4 dB was lost when a tone fell between FFT bins. Now a tone is shown at its own level within ±0.5 dB.

## NyashkChannel 1.0.15

- The spectrum on the EQ screen is now smooth: a curve between the FFT bins instead of straight segments and corners.

## NyashkChannel 1.0.14

- Several copies of the plugin in one project now open instantly: before, the second window took up to 1.5 s to open, and closing any window blocked the DAW for up to 1 s (a window waited for every window of our plugins in the process to close, not just its own). Because of this the first window in Bitwig could disappear for a second.

## NyashkChannel 1.0.13

- New buttons: the key sits in a recess in the panel, convex and matte; when switched on it glows from inside and the light falls softly on the panel around it (before, the glow was clipped by a rectangular frame).

## NyashkChannel 1.0.12

- Scales, ticks, LEDs and labels are now anti-aliased (drawn 4 times larger and scaled down), with no jagged edges.
- Additive glow, like real LEDs: a soft halo and a bright core.
- Smooth animations: buttons light up and fade out, the LED rings glide after the knob, the rim around a knob fades in smoothly.
- Optimisation: the screen refreshes 30 times per second (Opto was 60), and the animations add no extra redraws.

## NyashkChannel 1.0.11

- Design details: the knob pointer starts at the edge of the cap (like a real engraving), the side walls of the metal knobs catch the light, a thin rim glows around the knob you turn or hover, LED rings without extra ticks on the small knobs, peak-level marks on the LED scales, larger labels.

## NyashkChannel 1.0.10

- New design: modern analog hardware. The case, knobs, buttons and screens are rendered as real physical objects: machined aluminium knobs with a knurled wall, three-layer shadows, anodised metal with scratches, dust and worn edges, backlit buttons, LED arcs around the knobs, glass over the screens.
- Knobs: drag up / down (Shift for fine), mouse wheel, double-click for the default value, right-click to type a number. The value is shown on hover.

## NyashkChannel 1.0.9

- Oversampling is now flat up to 20 kHz at 44.1 kHz (a new polyphase half-band filter, images more than 100 dB down). Before, the top end was dulled at 44.1 kHz: −0.6 dB at 18 kHz and ≈ −5 dB at 20 kHz.
- Protection against NaN / inf from the host: one "broken" sample no longer breaks the plugin for good (before, the filters stayed stuck at NaN and the sound was gone until a restart).

## NyashkChannel 1.0.8

- High-frequency bells now have the same shape as analog ones all the way up to Nyquist: at 44.1/48 kHz a high bell no longer "cramps". For example, a +12 dB bell at 12 kHz gives +8.5 dB at 16 kHz, and +8.6 dB at 96 kHz too (before, it was +4.4 dB at 44.1 kHz).

## NyashkChannel 1.0.7

- **Click-free switches:** HP / LP, EQ, ANALOG, the expander / gate and the compressor on-off buttons used to cut over at once (the compressor turned off released up to its full reduction in a single sample, the filters restarted from a stale state). Every switch now fades over 10 ms and the filters keep running underneath; checked for every switch with a sharp-corner detector.
- New behaviour tests: the compressor follows its drawn curve at 2:1 / 4:1 / 10:1, attack ~8 ms (FAST ~0.4 ms), release matches the knob, gate removes its range below the threshold and leaves the signal alone above it, PAD -20 dB, phase, mono, SPLIT keys the dynamics without filtering the audio.

## NyashkChannel 1.0.6

- Level scale shows a plain 0 instead of +0.

## NyashkChannel 1.0.5

- Layout: the labels under the Line / Mic knobs and the EQ Q knobs no longer run into the panel borders; every panel has room at the bottom (window 1000 x 654).
- A window size saved by an older version is opened with the new proportions.

## NyashkChannel 1.0.4

- **Alt-tab fix (Linux):** after alt-tab, minimising or covering the window, parts of the picture (backgrounds, knobs, images) could stay blank until something on them moved. The window is now drawn again in full whenever the system throws its contents away, and pictures are no longer lost while the window is hidden or a frame is skipped.
- Smoother images in the CPU renderer (used when Vulkan is not available): pictures drawn smaller than their real size, such as knobs and photos, are now scaled with mipmaps instead of picking single pixels, so they no longer look grainy or jagged.

## NyashkChannel 1.0.3

- **Display fix:** the built-in CPU renderer (used when Vulkan is not available) drew pixels on the shared edges of triangles twice, which showed as brighter seams and specks in see-through fills (spectra, curves, bars). It now uses an exact fill rule like a GPU: every pixel is drawn once, without holes.
- Ratio: typing 19.5:1 no longer jumps to INF.
- Clicking a value box and pressing Enter no longer changes a value whose unit matters (for example "1.03 s" was read back as 1.03 ms). This affected the expander and compressor Release.
- No more "-0.0" read-outs. (Output)
- New automatic test: every parameter's text is typed back over its whole range and must give the same value.

## NyashkChannel 1.0.2

- **Filters on the graph:** the HP and LP filters are now part of the EQ curve, with markers and their frequencies (dashed when SPLIT sends them to the dynamics sidechain only).
- **DYN view:** a second graph view shows the expander / gate and compressor curve (output level against input level) with the thresholds and the live level moving on the curve. It opens by itself while you turn a dynamics knob; EQ / DYN buttons switch by hand.
- Value boxes have a gap between them, and a value that would not fit its box is drawn smaller instead of running over the frame.
- Gain reduction read-outs show 0.0 instead of -0.0.

## NyashkChannel 1.0.1

- **Live spectrum:** the output spectrum now runs behind the EQ curve.

## NyashkChannel 1.0.0

First release. VST3 for Linux, Windows and macOS.
