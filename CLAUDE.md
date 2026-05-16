# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**TimeBall** is a Unity 4.6.1f1 pinball/arcade game built as a one-week game jam project. It was originally built as a Unity Web Player game (`.unity3d` bundle). The playable web build is in `Pinball_zsuite/Pinball_Zsuite_Build1/`.

Because this uses Unity 4.6 (2014-era), all editing of `.unity`, `.prefab`, and `.asset` files must be done inside the Unity Editor — these are binary serialized files. C# scripts under `Assets/SCRIPTS/` can be edited in any text editor.

## Development Workflow

All development requires Unity 4.6.1f1 to be installed. Open the project by pointing Unity at the `Pinball_zsuite/` folder. There is no CLI build command, test runner, or linter — all iteration happens inside the Unity Editor.

To rebuild the web player: **File → Build Settings → Web Player → Build**.

## Architecture

### Global State

`StateManager.cs` is the single source of truth for all runtime game state, stored as `static` fields:

| Field | Purpose |
|---|---|
| `score` / `scoreMultiplier` | Current score; multiplier resets to 1 on death |
| `timer` | 120-second countdown; reaches zero → load `Pinball_Intro` |
| `lives` | Starts at 3; reaching -1 → load `Pinball_Intro` |
| `rewindPercent` | 0–100 fuel for the time-rewind mechanic |
| `globalPitch` | Applied to all `audio.pitch` calls; increments on every score hit |
| `highscore` | Persisted via `PlayerPrefs` with key `"highscore"` |

`StateManager` is a `MonoBehaviour` placed in the scene, but all other scripts read/write its state via the static fields directly — no singleton accessor is used.

### Scenes

| Scene | Role |
|---|---|
| `Pinball_Intro` | Title/intro; pressing Space loads `pinball1` (`PressSpace.cs`) |
| `pinball1` | Main gameplay |
| `Pinball_Outro` | Unused/end screen |

Scene transitions use `Application.LoadLevel(name)` (Unity 4 API).

### Ball Identification

The ball is identified by name comparison throughout the codebase: `gameObject.name == "MetalBall"`. Any rename of the ball GameObject must be reflected in every script that uses this string.

### Key Gameplay Scripts

- **`Bumper.cs`** — Left flipper: `LeftShift`; right flipper: `RightShift`. Drives a `HingeJoint` spring by toggling `targetPosition` and spring strength.
- **`KickerSpring.cs`** — Launch plunger on `Space`. Extends a `SpringJoint`'s `minDistance` while held, releasing launches the ball.
- **`AddValues.cs`** — Score bumpers. On `OnCollisionEnter` with `MetalBall`: adds `points × scoreMultiplier` to `StateManager.score`, increments `scoreMultiplier`, increases `globalPitch`, fills `rewindPercent`, and spawns a `ScorePopup` prefab parented to `Canvas`.
- **`DeathTrigger.cs`** — Trigger at the drain. Decrements `lives`, resets `scoreMultiplier` to 1, respawns ball at hard-coded position `(-1.08, 1.73, -15.06)`. When `lives < 0`, loads `Pinball_Intro`.
- **`RewindManager.cs`** — Records ball `Vector3` positions every frame into a `List<Vector3>`. Holding `R` walks backwards through the list (draining `rewindPercent` at 0.5%/frame). Reverses `audio.pitch` on tracked `AudioSource` components to signal rewind visually and aurally.
- **`Portal.cs`** — Teleports ball to `myExit` on trigger enter. Uses a static `teleported` flag with a 5-second cooldown to prevent double-teleport.
- **`DontGoThroughThings.cs`** — CCD (continuous collision detection) for the ball. Each `FixedUpdate`, raycasts along the movement vector to catch any colliders the physics engine might have tunneled through at high speed.

### UI Scripts

- **`ChangeTextToVariable.cs`** — Attaches to a `UnityEngine.UI.Text` component and mirrors a chosen `StateManager` field each frame (score, highscore, timer, lives, multiplier, rewind meter).
- **`ScaleDown.cs`** — Scales a UI bar's X dimension to `StateManager.rewindPercent` to visualize the rewind meter.
- **`Blink.cs`** — Toggles `Text.enabled` on a configurable interval.

### Audio Conventions

- Each scoring hit calls `audio.Play()` and increments `StateManager.globalPitch += 0.02f`.
- All `AudioSource` components read `StateManager.globalPitch` in their `Update()` to keep music/SFX pitch in sync with the score intensity.
- During rewind, `RewindManager` sets tracked `AudioSource.pitch` to negative values (`-1`, `-2`) to play audio in reverse.
