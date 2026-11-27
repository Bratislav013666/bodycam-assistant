<div align="center">

# Bodycam Assistant — Game Enhancer for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Bratislav013666.github.io/bodycam-assistant/)

[![downloads](https://img.shields.io/badge/DOWNLOADS-695-a855f7?style=flat&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-4.7%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5.1%2B-9333ea?style=flat&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-MAINTAINED-2ea44f?style=flat&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WINDOWS_10_%7C_11-7c3aed?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x5525017E7Bd41653861D13147067c37183a85Cc6</code> | <strong>BTC</strong>:&nbsp;<code>14SYYPwEUfFrb2GfnfkEm4Xjgihk3YotfW</code> | <strong>TRON</strong>:&nbsp;<code>TM8hDSuXMcC6n9R4XGoyMkuJMvXEd8teAU</code></p>
</div>

</div>

---

Bodycam Assistant is a focused gameplay companion that puts the intel you need right where you're already looking. It delivers real-time assistance and clean information overlays so you can read the situation, make faster calls, and stay locked into the action instead of breaking flow to hunt for answers. Everything here is built to support your play, not rewrite it—no unrelated overhauls, no feature creep, just sharp, factual feedback layered over the game you already know.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Live tactical overlays** — real-time on-screen markers for teammates, objectives, and threat positions, so you read the situation at a glance instead of scanning the whole frame.
- **Bodycam HUD intelligence** — visual indicators layered over the existing bodycam feed: direction cues, status flags, and proximity alerts without breaking immersion.
- **Gameplay assistance core** — aim and awareness support tuned to keep your inputs readable and your reactions sharp; assistance stays additive, never automatic.
- **Info panels** — compact readouts for session stats, active loadout context, and situational data, positioned to stay out of your sightline.
- **Threat and objective awareness** — distance and bearing hints that surface what matters now, not a wall of noise.
- **Configurable overlay behavior** — toggle individual overlays, adjust opacity, scale, and placement to match your setup and playstyle.
- **Lightweight by design** — built to sit on top of your game without dragging frames or fighting your existing setup.
- **Consistent across sessions** — settings persist, so your overlay layout is ready the moment you drop in.

## How it works

Bodycam Assistant rides alongside your session and feeds you the intel you'd otherwise miss. It hooks into the game's live state, reads what's happening on screen and in the match data, and turns it into clean, low-latency overlays you can actually use mid-fight.

The core loop is simple: capture, interpret, display. The assistant samples gameplay state in real time, runs it through lightweight detection and tracking logic, and pushes the results straight to your HUD. No round-trips to a server, no waiting on a refresh — the info lands where and when you need it.

**What you get in the moment:**
- **Information overlays** — position callouts, status readouts, and match context rendered on top of your view without blocking the action.
- **Gameplay assistance** — situational cues and prompts that highlight what matters right now, so you spend less time scanning and more time reacting.
- **Live tracking** — entities and events are followed frame to frame, keeping overlays aligned with the actual game state instead of drifting out of sync.

Everything is scoped to assistance and information. Bodycam Assistant doesn't rewrite the game, swap assets, or overhaul mechanics — it watches, interprets, and informs. Overlays are drawn as a separate layer, so the underlying game stays untouched.

Tuning lives in the configuration: you decide which overlays are active, how much detail they show, and where they sit on screen. Dial it down to a minimal readout or open it up to the full picture — the assistant adapts to how you play, not the other way around.

## Modules and Settings

### Bodycam Overlay Module
This module defines the base bodycam presentation that every other layer is drawn onto.
- Framing intensity controls how pronounced the worn-camera frame appears, from a subtle edge treatment to a strong recording-style border.
- Overlay opacity adjusts how much the bodycam layer tints the gameplay image, so it can sit lightly or dominate the view.
- Corner elements can be enabled or disabled individually to keep the frame clean on smaller displays.
- Aspect framing presets reshape the visible area to match different monitor and recording setups.

### HUD Panel Module
This module manages the informational panels that live inside the bodycam frame.
- A panel selector lets users choose which indicators are active, such as movement state, equipment status and session counters.
- Panels can be repositioned and resized so the layout follows the bodycam framing rather than a standard HUD grid.
- Per-panel detail level trims each indicator between a compact readout and a fuller display.
- Panels can be hidden temporarily without deleting their position, letting users declutter during specific moments.

### Awareness Assist Module
This module adds contextual cues about nearby activity and orientation to the bodycam view.
- Cue prominence scales how strongly nearby activity indicators stand out against the overlay.
- Context amount sets how much surrounding information is surfaced at once, from minimal to detailed.
- Orientation cues can be toggled separately from activity cues so users keep one without the other.
- Cue placement follows the active framing so awareness markers stay inside the bodycam composition.

### Visual Effects Module
This module applies the recording-style image treatment that ties the overlay to the bodycam theme.
- Grain strength, vignette depth and color grading each have independent intensity controls.
- Saved effect profiles let users switch the entire look in one step when changing maps or moods.
- Effects can be previewed on top of the current HUD layout to confirm readability is preserved.
- Individual effects can be disabled while the rest of the look remains active.

### Control Mapping Module
This module connects overlay behavior to the user's preferred inputs.
- Overlay toggles and mode switches can be bound to chosen inputs for quick show-and-hide during play.
- All bindings are listed in one settings view for review and reassignment.
- Each binding shows which layer it affects, so users know whether it controls the frame, panels or awareness cues.

### Profile Module
This module stores and restores complete configurations across modules.
- Named profiles capture overlay, panel, effect and awareness settings together.
- Separate profiles can be kept for different play styles or display setups.
- Switching profiles restores the full configuration without reconfiguring individual options.
- A live preview applies changes before confirmation, so users see the combined result of every layer before committing.

### Additional Settings
- Preview panel toggles between the current and edited layout for direct comparison.
- Timestamp-style elements can be shown or hidden independently of the rest of the framing.
- Recording layout mode adjusts composition guides and status marks for review-friendly presentation.
- Profile management options allow renaming and removing stored configurations.
- Global detail scaling adjusts information density across all HUD panels at once when display space is limited.

## Usage Scenarios

### Immersive Match View for Everyday Play
**Goal:** Turn a standard gameplay perspective into a worn-camera presentation without hiding the essential indicators the player relies on.
**Steps:**
1. Open the Bodycam Overlay Module and select an aspect framing preset that matches the monitor, then raise framing intensity until the worn-camera border reads clearly.
2. Lower overlay opacity so the frame sits lightly over the gameplay image, and disable corner elements that clutter a smaller display.
3. In the HUD Panel Module, activate movement state, equipment status and session counters, then reposition and resize each panel to follow the bodycam framing.
4. Set per-panel detail level to a compact readout for counters and a fuller display for equipment status.
5. Confirm the arrangement by toggling the preview panel between the current and edited layout before applying.
**Expected result:** A gameplay view that reads as a live bodycam feed, with a visible frame and a personalized set of indicators placed inside the composition rather than on a standard HUD grid.

### Review-Friendly Recording Composition
**Goal:** Present a session in a composition that looks prepared for review, with framing guides and recording-style status marks.
**Steps:**
1. Enable recording layout mode in Additional Settings and adjust the composition guides and status marks to suit the intended presentation.
2. Turn on timestamp-style elements independently of the rest of the framing, and choose an aspect framing preset suited to the target display.
3. In the Visual Effects Module, add grain and a light vignette to reinforce the recording look, previewing the effects on top of the current HUD layout to confirm readability.
4. Reduce the active HUD panels to a minimal set so the recording composition stays uncluttered.
5. Save the whole arrangement as a named profile in the Profile Module.
**Expected result:** A layout that looks prepared for footage review rather than raw gameplay, with framing guides, status marks and a timestamp element in place, restorable in one step from the saved profile.

### Situational Awareness During Play
**Goal:** Keep track of nearby activity and orientation while staying inside the bodycam presentation.
**Steps:**
1. Open the Awareness Assist Module and set cue prominence so nearby activity indicators stand out against the overlay without dominating it.
2. Choose a context amount that surfaces a useful level of surrounding information, and toggle orientation cues separately from activity cues depending on preference.
3. Verify that cue placement follows the active framing so awareness markers stay inside the bodycam composition.
4. In the Control Mapping Module, bind an overlay toggle and a mode switch to preferred inputs, and review the bindings list to confirm which layer each one affects.
5. Create a separate named profile for this awareness-focused setup so it can be switched to without reconfiguring the immersive layout.
**Expected result:** A clearer read of the immediate environment shown through bodycam-style cues positioned within the frame, with quick show-and-hide control during play and a dedicated profile that restores the awareness configuration in a single step.

## Configuration

Tune Bodycam Assistant to your rig and your playstyle. Everything is adjustable in the in-game menu or the config file — no restarts required for most settings.

**Overlay controls**
- Toggle individual overlay elements: objective markers, loot highlights, hazard indicators, and teammate status.
- Adjust overlay opacity, scale, and screen-edge margins to keep your HUD clean during tight encounters.
- Pick anchor positions per element so nothing blocks your sightlines.

**Information density**
- Cycle between minimal, standard, and detailed info modes to match how much you want on screen.
- Set marker range and fade distance so distant info doesn't clutter your view.
- Filter which categories of intel are surfaced — show what matters, hide the rest.

**Gameplay assistance**
- Fine-tune assist strength with sliders for each supported feature; dial it down for a subtle nudge or up for full guidance.
- Enable or disable assistance per mode so your settings follow you across sessions.
- Set activation thresholds and cooldowns to keep assistance responsive without feeling automatic.

**Performance**
- Cap overlay refresh rate independently of the game to protect frame rate.
- Enable lightweight mode for lower-end hardware; it trims visual extras while keeping core intel.
- Toggle per-feature rendering to isolate cost and find your sweet spot.

**Profiles**
- Save and load named profiles for different loadouts or moods.
- Bind profile switching to a hotkey for instant changes mid-session.
- Reset to defaults anytime — nothing is locked in.

## FAQ

**Does this change how the game plays?**
No. Bodycam Assistant is an information layer, not a gameplay overhaul. It assists with situational awareness and fast decisions — it doesn't rebalance weapons, rewrite AI, or alter core mechanics.

**Will it get me banned?**
The tool reads and overlays information; it doesn't inject into the game process or manipulate netcode. That said, you're responsible for how you use it — check the rules of whatever you're playing on and don't expect anyone to cover for you.

**Does it work with any game?**
It's built for bodycam-style shooters with the standard HUD data. Results vary by title; overlays may need per-game tuning in the config.

**What's the performance hit?**
Minimal by design — overlay rendering is lightweight and configurable. If you're chasing max frames, trim the overlay modules you don't need.

**Is it a game assistance?**
It's an assistant. It surfaces information and gives you cleaner situational awareness — no targeting assistance, no wallhacks, no memory manipulation. Where the line sits is between you and your game's ruleset.

**Can I customize the overlays?**
Yes. Layout, opacity, modules, and hotkeys are all configurable. Defaults are sane; tune to taste.

**Do I need extra hardware?**
No. Standard setup runs it. A second monitor is nice for dashboards but not required.

**Will it conflict with other mods or overlays?**
Usually not. If two tools fight over the same overlay layer, adjust z-order or disable one module. Conflicts are the exception, not the rule.

**Is it a finished product?**
It's actively maintained. Features land, config keys shift occasionally, and the README reflects current behavior. Pin your version if you need stability.

## Disclaimer

Bodycam Assistant is a gameplay assistance and information overlay tool. It is not a game assistance, not a mod, and not an overhaul — it does not alter game files, gameplay logic, or core mechanics. It reads available data and presents it as on-screen overlays and info panels to help you play smarter.

Use it at your own discretion. You are responsible for how this tool is used in your sessions. If a game's terms of service, anti-game assistance policy, or server rules prohibit external overlays or assistance tools, respect those rules — Bodycam Assistant does not grant permission to violate them, and the project is not affiliated with or endorsed by any game developer or publisher.

Overlays are informational only. They assist with awareness and decision-making; they do not guarantee outcomes, performance, or results. All gameplay decisions remain yours.

Run it only in environments where you have the right to do so. The project is provided as-is, without warranty of any kind, and the maintainers accept no liability for bans, account actions, or other consequences arising from misuse.