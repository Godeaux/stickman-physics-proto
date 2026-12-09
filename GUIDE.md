# Stickman Physics — from absolute scratch

A guide to understand the whole system and rebuild it yourself.
Everything below describes the actual code in `index.html` (build 21).

> **Status note:** sections 1–11 document the earlier build-21 engine (sine foot
targets, positional walking, arm-follow). The prototype is now **v5.1**. See
**§12 Design principles** for the ratified source-derived contract, and
`index.html` for current behavior.

## 0. The big picture

There are two layers, and keeping them separate is the whole design:

**The engine** — generic. Knows about points, forces, constraints, time, input.
Knows nothing about "Brawler", "Grunt", or "punch".

**The content** — three registries near the top of the file: `CLASSES`, `MODES`,
`ENEMIES`. Pure data plus small functions. Adding content never touches the engine.

What you are actually looking at on screen: 11 dots, some springs between them,
a few rules that move them, and a renderer that draws lines between the dots.

There is **no character object and no walk animation**. Standing and walking are
*emergent* — they happen because of how forces and constraints interact. That is
the single biggest mental leap.

## 1. Verlet integration — the foundation

Most game physics stores position **and** velocity. This engine stores position
and *previous position*:

```js
p = { x, y, px, py }   // px/py = where the point was last frame
```

Velocity is implied: `v = x - px`.

Each step:

```js
const vx = (p.x - p.px) * CFG.damping;  // damping 0.99 = lose 1%/frame
const vy = (p.y - p.py) * CFG.damping;
p.px = p.x; p.py = p.y;                 // save old position
p.x += vx + f;                          // f = per-frame acceleration
p.y += vy + f;
```

`f` is not a Newton. It is a tiny per-frame nudge: -2, 0.05, 1.5.

**The distinction that explains every bug we hit:**

- Change `x` but **not** `px` → next frame sees a bigger `x - px` → you injected
  velocity. Call this an **impulse**.
- Change `x` **and** `px` by the same amount → `x - px` unchanged → you moved it
  without adding momentum. Call this a **positional nudge**.

Everything else is built from these two moves.

## 2. The skeleton

`makeSkeleton()` creates 11 points with fixed indices:

```
0 head   1 neck   2 hip
3 left elbow   4 right elbow
5 left hand    6 right hand
7 left knee    8 right knee
9 left foot    10 right foot
```

Two lists define the body:

- `lines` — which point pairs to *draw* (10 segments)
- `bones` — which point pairs must stay a fixed distance, with stiffness (0.5
  on each end). Bone rest lengths are measured from the initial layout.

There is also one weak bone between the knees (7↔8, stiffness 0.1) to stop them
splaying apart.

**Constraint solving** (after integration):

```js
dx = B.x - A.x; dy = B.y - A.y; d = distance
err = restLength - d
A.x -= ux * err * kA     // ux,uy = unit direction
B.x += ux * err * kB
```

This is a **position correction**, not a force. `CFG.iterations = 4` means the
whole pass runs four times per frame. More iterations = stiffer body. With 1
iteration the shape falls apart under load — that is what made legs explode.

**Ground:** any point with `y > groundY` is snapped back to `groundY`, horizontal
velocity damped by `groundFriction`, vertical velocity reflected by `bounce`.
That is the only thing keeping feet on the floor.

## 3. The three ways to move a point

1. **Force / impulse** — `p.y += f`, px untouched. Adds velocity. Used for posture.
2. **Positional nudge** — `p.x += d; p.px += d`. No new velocity. Used for walking
   foot targets and for moving the whole body forward.
3. **Constraint correction** — derived from distance errors. Automatic.

When something looks wrong, ask *which move-type did I use?* Almost every bug in
this project was an impulse where a positional nudge belonged:

- Arms creeping into a victory pose → repeated impulses accumulated velocity.
- Feet flying to y=99 → planting a foot while the hip kept translating created a
  huge distance error, and the constraint yanked the foot violently.
- Floating → an upward impulse with no downward force to cancel it.

Rule of thumb: **positional for settling, impulse for reacting.**

## 4. Standing up (posture)

There is no stand animation. Gravity is nearly off (`0.05`). Instead every joint
gets a constant force:

```
head -2   neck 0   hip -0.65
elbows 0  hands 0  knees 0.05  feet +1.5
```

Negative y is up. Head and hip are pulled up, feet pushed down, bones transmit the
tug-of-war, ground clamps the feet. Net result: a taut figure standing ~47px above
the ground.

That is why turning the **gravity** knob did nothing — gravity was never what held
it up or dropped it. The per-joint posture forces were.

Arms stay at the sides from **constraints**, not forces: two weak neck→hand links,
rest length 42, stiffness 0.05 — invisible elastic bands. Giving elbows a negative
force made them point at the sky, exactly as you predicted. Constraints fixed it.

## 5. Walking

Two things happen while moving:

**a) Whole body translates** by `mv = dir * speed * dt`, positionally
(x and px together), so no momentum is added.

**b) `legPhase` advances** at `2π / stepInterval` (one full cycle per 0.45s).
For each foot:

```js
horizontal target = hip.x + dir * stride * sin(legPhase)   // left foot
                    hip.x + dir * stride * -sin(legPhase)  // right foot
vertical target   = groundY - lift * max(0, cos(legPhase))
```

The `+sin` / `-sin` pair makes the legs move in opposite directions → they cross
past each other. The `max(0, cos)` makes each foot lift *only on its forward half*
→ it reads as stepping, not sliding.

Targets are applied positionally with `footK = 0.4` (move 40% toward target per
frame). `stride` = how far they cross, `lift` = step height.

**Arms counter-swing using a different method**: a velocity-injecting nudge toward
a bounded target relative to the neck (`armFollow 0.06`). Bounded target is why it
does not accumulate. Two different methods for two different jobs.

## 6. Combat and auto-targeting

`nearestEnemy()` loops actors, keeps opposite-kind and alive ones, returns the
closest hip.

`combat()`:
- direction from your right hand to their hip, normalized → `(nx, ny)`
- `fired = distance < range && cooldown <= 0`
- calls `MODES[a.weaponMode].impulse(a, nx, ny, fired)`
- if fired and mode has a projectile → spawn it with velocity `(nx, ny) * speed`
- otherwise melee → contact damage when hand is within `headRadius * 4`
- resets cooldown

Not firing but in range → `impulse(..., false)` = continuous aiming nudge.
Out of range → `impulse(0, 0, false)` = relax.

**A mode is just hand-link geometry + an impulse function.** That is the entire
plugin interface. Add a new object to `MODES` and it works everywhere.

`hurt()` sets each `px/py` slightly offset from `x/y` → injects random velocity →
knockback works through the same physics, no special animation.

## 7. Enemies and ragdoll

An enemy is: `classId` (which skeleton and stats), `hp`, a `brain` name, `speed`.

`brainDir()` is a small switch:
- `chase` — move toward the target if more than 6px away
- `keepDistance` — retreat if closer than `keepAt`, advance if farther than
  `keepAt + 40`, otherwise hold

On `hp <= 0`: `alive = false`, `ragdoll = true`. `integrateActor()` then gives
*every* joint a uniform `ragdollGravity 0.6` and cuts all posture forces → the body
collapses limp. Same engine, different force table.

## 8. Coordinates and rendering

**Fixed logical world: 512 × 384.** Physics never sees your browser size.

`resize()`: CSS width = `min(innerWidth - 20, 800)`, height = `width * 384/512`.
Canvas backing store = `512 * dpr` by `384 * dpr`. The world is always 512 units
wide no matter the phone — that is why scrolling and the mobile URL bar cannot
move the ground.

`toWorld()` converts pointer CSS pixels into world units using the canvas rect
and the scale factor. The joystick sits at world `(70, 309)`, radius 46.

`frame()` uses a **fixed timestep**: accumulate real elapsed time, run `step(1/60)`
up to five times, then draw. Physics behaves the same on a 60Hz and 120Hz screen.

## 9. How to build it yourself — in order

1. One point. Verlet integration. Draw a dot. Add gravity.
2. Two points + one bone. Watch the distance constraint work.
3. Eleven points + bones. Draw the lines and head circle. You have a ragdoll.
4. Ground clamp. Now it collapses on the floor.
5. Per-joint posture forces. Now it stands up.
6. Rigid translation + sine foot targets. Now it walks.
7. Neck→hand constraints and arm swing.
8. Registries (`CLASSES`, `MODES`, `ENEMIES`).
9. Enemies, brains, auto-targeting, cooldowns, projectiles.
10. Ragdoll on death.
11. Fixed timestep, resize, joystick, live tuning panel.

Do not skip steps 1–3. Every later mystery is easier when you can see the dots.

## 10. Deploying

Single HTML file on the `gh-pages` branch. Push → GitHub Pages rebuilds (~30–90s)
→ live at the Pages URL. Cache is 10 minutes, so append `?v=N` to bust it.
**Always verify the `build N` marker on the live page before claiming it shipped.**

## 11. Where to experiment

The tuning panel (bottom of the page) exposes nearly every constant live.
`stride`, `lift`, `footK` control the walk; `armSwing`, `armFollow`, `armLinkRest`
control the arms; `headForce`, `hipForce`, `footForce` control posture. Move one
slider at a time and watch what breaks — that is the fastest way to build intuition.

## 12. Design principles (source-derived, ratified)

These are the patterns that kept appearing when we inspected the game source.
They are the contract for new work: if a change needs a persistent pose or a
scripted motion, it is fighting the design.

- **Impulse-driven** — actions are one-frame nudges to velocity; physics produces
  the motion. This is the distinctive one. Its opposite is *pose-driven* or
  *kinematic*, which is exactly the rigidity we removed.
  - Source: `Pg.prototype.sa` does `this.a[a][5].x += 4` once, with an
    opposite-shoulder counter and a hip nudge. No target position is ever set.
- **Transient action state** — `g[a]` / `activeHand` exists only during the action
  and is cleared on contact. No persistent "who holds what" ownership. The hand
  is a claim, not a binding.
  - Source: `set()` initializes `g[a] = -1`; `sa`/`ta`/`ua` set it on fire and
    reset it to `-1` on hit or expiry.
- **Constraint-based / Verlet** — the skeleton is points plus distance
  constraints (`Y`, `W`), with velocity implicit in current-vs-previous position.
  - Source: every attack method ends with the same `Y(a[0],a[1],…)`,
    `Y(a[1],a[2],…)` block. `px/py` are never stored as a separate velocity.
- **Emergent / procedural animation** — motion is a consequence of local rules
  and constraints, not authored keyframes or poses.
  - Source: standing, walking, and weapon arcs are all outputs of forces +
    constraints. There is no animation track.
- **Presentation decoupled from simulation** — the renderer draws weapons at
  fixed hand indices by weapon type; the hit-test reads the transient hand. Two
  subsystems, intentionally not sharing state.
  - Source: `Pg.prototype.b` draws from `step[a]` (weapon type) at fixed indices
    `5`/`6` and never reads `g[a]`; `sa` hit-tests `this.a[a][g[a]]`.

### Consequences for our Knight

- Sword graphic at hand `6`, shield at hand `5` — fixed overlay positions, not
  bindings. They cannot migrate or stack.
- `activeHand` is set on fire and cleared on contact or expiry; never persisted
  as "which hand holds what".
- Blade visual angle is the continuous shoulder→hand direction; the hit segment
  may aim separately via `aimAng`.
- `sword_swingImpulse` is a multiplier on the one-frame impulse, not a pose
  strength.
- Dead knobs are deleted, not left disconnected in the panel.
