# Release notes

## v1.4.0 — 2026-12-08

### Slide Border ([#1](https://github.com/theomirzakhanian/Jitter/issues/1))

New **Slide > Border** popup chooses what fills the edges a slide or zoom-out
exposes: **Off** (transparent, as before), **Repeat Edge**, **Tile** or
**Mirror**. It also applies to RGB Split and Blur sampling. Off is the default,
so existing comps render unchanged. Uses Twitch's original Border disk ID.

### Master Speed works ([#3](https://github.com/theomirzakhanian/Jitter/issues/3))

**Speed** now multiplies every operator's Twitches/sec: 100 keeps the rate you
set, 200 twitches twice as often, 50 half as often, and 0 stops all twitching.
The range now goes up to 500. The default stays 100, so saved comps keep their
timing. **Master Amount** scales every operator's strength (50 halves the
slide, 0 leaves the layer untouched); new tests now check this end to end.

### Slide and Scale Motion Blur ([#4](https://github.com/theomirzakhanian/Jitter/issues/4))

**Slide > Motion Blur** and **Scale > Motion Blur** now render. The value is the
shutter as a percentage of one frame, centred on the frame: 100 blurs across a
full frame of movement, 50 across half. Jitter samples the slide and zoom
across the shutter and averages them, using more samples the further the layer
travels, so still moments cost nothing extra. Works with every Border mode.
Both default to 0, so existing comps render unchanged.

### Validation

Engine tests check that Master Amount scales linearly and that Speed rescales
time exactly. The mocked AE pipeline checks Border modes, Master Amount,
Speed 0 and both motion blurs in 8-bit and 16-bit output.

### Known limitations

An active Blur still overrides RGB Split. Spread is inactive at Direction
0/360. Several advanced controls remain placeholders; Color, Light and Blur
approximate Twitch. See the [README](README.md) for the full list.
Automated/mocked checks do not replace testing in each AE version.

## v1.3.0 — 2026-09-12

### RGB separation independent of Slide Amount

Lowering Slide Amount no longer suppresses RGB separation. The reported setup
(Master Amount 10, Slide Amount 10, RGB Split 100) now keeps strong chromatic
separation with a small base shake. Slide Amount 0 also allows RGB-only motion.
Master Amount, Slide's enable switch, seed, event rate and easing still apply.

The blend behavior is retained: RGB Split 0 follows the base slide, while RGB
Split 100 uses independent channel motion. Parameter order and disk IDs have
not changed. The same correction applies to the legacy Twitch registration.

**Upgrade note:** existing comps with RGB Split can render more strongly,
particularly at low Slide Amount. Review them before export and lower RGB Split
as needed. This is a Jitter behavior correction, not verified frame-for-frame
parity with Video Copilot Twitch. Keep an older release for exact old renders.

### Easier download and installation

- Direct latest-release link and clear binary-versus-source download guidance.
- A step-by-step installation guide included in the downloadable zip.
- First-use RGB settings, upgrade instructions and troubleshooting.
- Version 1.3.0 embedded in the plugin bundle for installed-version checks.
- About/help links point to Jitter, and Release builds explicitly include
  Apple Silicon and Intel architectures.
- Explicit supported formats, public-release status and known limitations.

### Validation

Engine regression tests exercise the 10/10/100 report, Slide Amount independence,
partial/full split, Master Amount scaling and disabling controls. The mocked AE
pipeline verifies visible RGB separation in both 8-bit and 16-bit output.
The experimental Twitch-engine tests remain separate from the active renderer.

### Known limitations

An active Blur still overrides RGB Split. Master Speed was inactive (fixed in
v1.4.0), and Spread is inactive at Direction 0/360. Several advanced controls remain placeholders;
Color, Light and Blur approximate Twitch. See the [README](README.md) for the
full list. Automated/mocked checks do not replace testing in each AE version.

## Earlier releases

See [GitHub releases](https://github.com/theomirzakhanian/Jitter/releases) for
v1.2.0 and earlier release notes and binaries.
