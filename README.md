<p align="center"><img src="docs/icon.svg" width="112" alt="etincelle"></p>

# etincelle

[Website and samples](https://javimosch.github.io/etincelle/)

Free for noncommercial use. **Commercial use needs a licence: javi@intrane.fr** ([terms](COMMERCIAL.md)).

Fire, smoke, dust and explosion flipbooks from a short text file, for agents. One native binary, no GPU, no engine, no art files.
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

## Telemetry

etincelle sends anonymous usage counts after `bake`: tool, version, install/run/error, verb, OS, architecture, exit class and time.
No identity, arguments, file names, paths or your data. It says so on stderr the first time. `etincelle telemetry` prints the exact payload.
Turn it off with `ETINCELLE_TELEMETRY=0`, `DO_NOT_TRACK=1` or `etincelle telemetry --off`; it is off in CI. It waits at most 2 seconds and never changes
output or exit code.

`etincelle update` replaces the binary with the latest release after checking its sha256 (needs curl). Linux x86-64.

More from [Machin Technologies](https://machin-technologies.intrane.fr).
