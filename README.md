# RINGFALL — a Halo-style arena shooter

A first-person wave-survival shooter in the spirit of Halo, built with Three.js. No build step, no assets — one HTML file, all geometry and sound generated in code.

## Run it

```bash
cd /Users/mememarketer/Pentagon/Halo
python3 -m http.server 8765
```

Then open http://localhost:8765 in your browser and click **Deploy**.
(Any static server works; it just can't be opened via `file://` because of ES module imports.)

For the character showcase, open http://localhost:8765/inka.html (see below).

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Aim |
| Left click (hold) | Fire MA5C assault rifle |
| Shift | Sprint |
| Space | Jump (floaty, Halo-style) |
| R | Reload |
| G | Throw frag grenade |
| Esc | Pause |

## Features

- **Halo-style vitals**: recharging energy shield over non-recharging health, with shield-break and recharge audio cues
- **Two enemy types**: Grunts (orange, methane tank, green plasma) and shielded Elites (blue, faster, harder-hitting) from wave 3
- **Escalating waves** with ammo/grenade resupply between rounds
- **Motion tracker** radar with sweep, range rings, and per-type enemy blips
- **Frag grenades** with bounce physics, area damage, and self-damage
- **The ring** arcing across the sky, plus a Forerunner-styled arena: central spire, glowing pillars, cover blocks
- **Synthesized audio** via WebAudio — gunfire, plasma, hitmarkers, shield-down, recharge, explosions — zero asset files

---

# INKA // INKFLOW — character showcase (`inka.html`)

A second scene: the character **INKA** (alias INKFLOW, a street-performer/fighter) built procedurally from her reference sheet and rigged with a hand-authored walk cycle and a performance moveset. Open http://localhost:8765/inka.html.

## Character

Procedural humanoid matching her sheet: split-dye double-bun hair (green crown / white sides + blunt bangs), glowing pale eyes that cast light, dark skin with ink-band tattoos, a tan tactical vest over a black tank, the glowing red **INKFLOW pendant** (pulses + lights her chest), two-tone cargo pants with knee pads and pockets, fingerless tactical gloves, and chunky boots.

## Movement

- **Walk cycle** tuned to her "movement is expression" theme — opposite-phase stride with knee bends, counter-swinging bent arms, hip sway + pelvis rotation, torso counter-twist, a confident bounce and slight forward lean, plus a head that carries with attitude. Eases between a breathing idle and the full strut.
- **Performance emotes** (PERFORM panel): **Fighting Stance** (loop, fists-up guard with periodic jab), **Dance** (loop groove), **Spin** (one-shot flourish with a full eased revolution), **Flourish** (one-shot performer's bow). One-shots auto-return to walking; movement input cancels a held emote.

## Controls

| Input | Action |
|---|---|
| Drag | Orbit / look |
| Scroll | Zoom |
| Click ground | Send her to that spot |
| WASD | Drive her directly (camera-relative) |
| Follow / Orbit Cam | Camera mode |
| Pause Walk | Stop auto-wander |
| Pace slider | Stroll ↔ speed-walk |
| PERFORM buttons | Trigger her moves |
