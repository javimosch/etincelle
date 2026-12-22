<p align="center"><img src="docs/icon.svg" width="112" alt="etincelle"></p>

# etincelle

[Website and samples](https://javimosch.github.io/etincelle/)

Free for noncommercial use. **Commercial use needs a licence: javi@intrane.fr** ([terms](COMMERCIAL.md)).

Fire, smoke, dust and explosion flipbooks, fire spread maps and ready-made Godot 4 scenes, from a short text file, for agents. One native binary, no GPU, no engine, no art files.
It simulates the gas in 3D, renders it with a sun and a sky, and writes an atlas of transparent PNG frames you play as a billboard sprite in any engine.

    curl -fsSLO https://github.com/javimosch/etincelle/releases/latest/download/etincelle-linux-x86_64
    curl -fsSLO https://github.com/javimosch/etincelle/releases/latest/download/etincelle-linux-x86_64.sha256
    sha256sum -c etincelle-linux-x86_64.sha256
    chmod +x etincelle-linux-x86_64 && ./etincelle-linux-x86_64 install     # ~/.local/bin/etincelle

    etincelle guide                          # the file format, as JSON
    etincelle bake fx.fx --out out           # out/NAME.png, JSON on stdout
    etincelle bake fx.fx --out out --relight # plus NAME.light0..2.png

An effect file:

    effect boom explosion
      time sunset
      seed 3
      radius 1.4
      heat 2.0
      sparks 80

Kinds: `explosion` (one blast, fades out), `dust`, `smoke` (loops), `fire` (loops). `etincelle guide` lists every key: time of day,
sun direction, grid and sheet size, frames, heat, rise, swirl, radius, ring, camera pitch, sooty shell, sparks, tints, and more.

## Output

One PNG atlas per effect (straight-alpha RGBA, columns = ceil(sqrt(frames)), so 64 frames make 8x8) and one JSON line per effect:
`columns`, `rows`, `frames`, `frame_px`, `loop`, `pivot` (the ground contact, 0..1 from the top-left), `emitter_radius`, the light used,
and the time it took. A 96-cell simulation with 64 frames at 256 px takes roughly 15 to 25 seconds on 8 threads.

## Relightable sheets

`--relight` writes three more sheets holding six sun terms (light from +x -x +y -y +z -z of the camera), a sky term and the fire's own emission.
The Godot shader `etincelle.gdshader` in the release's `etincelle-extras.tar.gz` recombines them for any sun direction and colour,
so one bake serves every time of day and the camera can orbit without the shading lying. Import the sheets with sRGB off.
The prelit sheet is enough for a fixed time of day.

## In Godot

A `Sprite3D` with `hframes`/`vframes` from the JSON, billboard on, unshaded, transparent, and an `offset` from `pivot`:

    s.hframes = m.columns; s.vframes = m.rows
    s.offset = Vector2((0.5 - m.pivot[0]) * m.frame_px, (m.pivot[1] - 0.5) * m.frame_px)

Step `s.frame` at 30 fps. For a flat ground shockwave, bake a dust effect with `ring 1.0` and `pitch 90` and lay the sprite on the ground.
`etincelle-extras.tar.gz` also holds example effect files (a 57-effect variety set and a 16-effect combat set) and the small Godot combat scene.

## Fire looks and palettes (0.2)

![torch, candle, campfire, bonfire, gas, magic, thruster, green torch, and the torch in lithium red](docs/fire-looks.jpg)

A `look` sets a bundle of keys for one kind of fire (`torch`, `candle`, `campfire`, `bonfire`, `gas`, `magic`, `thruster`, `greentorch`); keys written after it override it.
`palette` picks one of 14 flame colour ramps by the heat of the gas: `flame`, `gas`, `copper`, `sodium`, `lithium`, `potassium`, `strontium`, `boron`, `jet`,
`methane`, `vacuum`, `xenon`, `arc`, `wisp` (the colours of metal salts in a flame, and of engine plumes). `tongue` breaks the glow into tall licks,
`attach` keeps the foot of the fire rooted, `exposure` sets the shoulder. Without these keys the output is byte-for-byte what 0.1.1 made.

    effect torch fire
      time night
      look torch
      palette copper        # a green torch

This is a baked flipbook seen from one side, not a lit 3D scene: it plays as a billboard in any engine, and it will not match a real-time volumetric renderer that lights the ground and the logs around the flame.
`--godot` gives the light that does that job (below).

## Godot 4 scene (0.2)

    etincelle bake examples/fire.fx --out game/fx --godot [--godot-path res://fx] [--size-m 3]

writes `NAME.tscn` next to each atlas: a billboard `Sprite3D` (hframes and vframes from the atlas, offset from the pivot, pixel size from `--size-m`),
an `AnimationPlayer` that steps the frames at 30 fps and autoplays (looping for fire and smoke), and for fire and explosions an `OmniLight3D` in the colour of the flame
whose energy flickers (fire) or flashes and dies (explosion) on a second animation track. No script needed: instance the scene.

![a torch and a campfire instanced in a Godot 4 scene, each with its flickering light on the floor](docs/godot-fire.jpg)

## Fire spread (0.2)

    etincelle spread examples/blaze.spread --out game/fx --godot

![the fire at six moments: a wind from the left carries it through forest and grass, stopped by the river except at the gap](docs/blaze.jpg)

A text map of fuel (`. g s f h w r`: bare, grass, shrub, forest, house, water, road), a `wind SPEED DIR`, `humidity` and `ignite X Y [T]` points. The output says, for every cell,
when it catches and when it burns out: the travel time between cells is the distance over a spread rate that depends on the fuel entered, the wind along the step, the moisture and a little noise,
and embers jump downwind in a strong wind. Water and roads stop the front (a gap in them lets it through). Deterministic for a seed.

- `NAME.spread.json`: sizes, wind, totals, a ten-point curve (burning and burnt cells), and `events` (x, y, time, fuel, burn time) for a game to spawn fire scenes from, one cell in every few
- `NAME.ignite.png`: the time map as a texture (R + 256 G = catch time in 0.1 s, 65535 = never; B x 2 = burn seconds)
- `NAME.preview.png`: the map at six moments
- with `--godot`: `NAME.gdshader` (a ground overlay driven by one `fire_time` number) and `NAME.tscn` (a plane that plays the whole fire)

## Telemetry

etincelle sends anonymous usage counts after `bake`: tool, version, install/run/error, verb, OS, architecture, exit class and time.
No identity, arguments, file names, paths or your data. It says so on stderr the first time. `etincelle telemetry` prints the exact payload.
Turn it off with `ETINCELLE_TELEMETRY=0`, `DO_NOT_TRACK=1` or `etincelle telemetry --off`; it is off in CI. It waits at most 2 seconds and never changes
output or exit code.

`etincelle update` replaces the binary with the latest release after checking its sha256 (needs curl). Linux x86-64.

More from [Machin Technologies](https://machin-technologies.intrane.fr).
