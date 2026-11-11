# Prompting an artful plugin interface: the Nocturne example

An example prompt for turning a plugin exported from Phausto to JUCE into an artful interface.
It merges the prompts that produced the *Nocturne* demo (an echo, transposer and bit crusher played
by bats, wolves and Dracula) with the design decisions that came out of iterating on it.
Paste it into your LLM with the generated files, then swap the creatures and parameters for your own.

## What to attach

- `PhaustoParams.h` (the generated parameter table)
- `PluginEditor.h` and `PluginEditor.cpp` (the generated generic editor)
- `PluginProcessor.h`, if your LLM needs to see that the processor exposes `apvts`

## The prompt

```markdown
I made an audio plugin with Phausto (Faust DSP in Pharo) and exported it to JUCE. Attached are the
generated files:

- `PhaustoParams.h`: the parameter table and `createLayout()` for the APVTS. Generated, do not edit.
- `PluginEditor.h` / `PluginEditor.cpp`: a generic editor with one slider per parameter.
- The processor (`EffectAudioProcessor`) exposes `juce::AudioProcessorValueTreeState apvts`.

The DSP is a stereo effect: a bit crusher, a pitch transposer, and an echo with separate left and
right chains.

Replace the generic editor with an artful one. The interface is a scene, not a panel of knobs:
every parameter belongs to a creature, and what you see must tell the truth about what you hear.

### The scene

A gothic night: dark indigo sky, stars, a big moon, a castle on a hill in the middle, drifting mist.
Creatures are near-black silhouettes with moonlit rim light, the castle has warm flickering windows,
and red is the accent colour.

- Castle: in the centre, in front of the moon. It does nothing.
- Two bats, one per echo chain (left bat = left chain, right bat = right chain). Each bat is an XY
  pad you drag around its half of the sky:
  - distance from the castle = echo time (on a square-root curve, so short delays get more room)
  - height = feedback
  - the bat calls every couple of seconds and the call comes back as rings, one per repeat, each
    fainter by the feedback; longer echoes make the wings beat slower.
- Dracula: when a chain's feedback reaches 85%, the echo hardly dies any more, so lightning strikes
  that bat and it turns into Dracula's true form, a frightening winged demon: hulking and hunched,
  horns, bat ears, huge torn crimson bat wings lit from behind, hooked claws and talons, glowing
  eyes, a fanged maw that roars when grabbed. Below 80% he turns back into a bat. While a demon is
  out, the moon turns blood red.
- Two wolves sitting on rocks in the foreground, facing the castle:
  - left wolf = transposer: drag up and it raises its head and howls higher, drag down and it
    lowers its head and growls; the howl arcs get closer together as the pitch rises.
  - right wolf = bit crusher: drag down and it falls apart into pixels; block size and number of
    shades follow the bit depth (16 bit is a clean wolf, 2 bit a handful of blocks); its eyes stay lit.

### Parameters

| Parameter ID       | Range                | Creature   | Gesture         |
|--------------------|----------------------|------------|-----------------|
| `echoLDuration`    | 0.01 to 4 s          | left bat   | horizontal drag |
| `echoLFeedBack`    | 0.01 to 1            | left bat   | vertical drag   |
| `echoRDuration`    | 0.01 to 4 s          | right bat  | horizontal drag |
| `echoRFeedBack`    | 0.01 to 1            | right bat  | vertical drag   |
| `PhTransposeShift` | -24 to +24 semitones | left wolf  | vertical drag   |
| `PhBitCrusher`     | 2 to 16 bit, step 2  | right wolf | vertical drag   |

### Interaction

- Drag to play, double-click to reset to the default, mouse wheel to nudge, shift-drag for fine
  control on the wolves.
- While a creature is hovered or dragged, show its value next to it; keep small labels on screen.
- Bind each parameter with `juce::ParameterAttachment` (begin and end gestures), so host automation
  and undo work and the scene follows automation smoothly.

### Look and feel

- Everything drawn in code (paths and gradients), no image files.
- Original designs only: no characters, logos or sprites copied from games, films or other works.
- 16:9: 960 x 540 by default, resizable with a fixed aspect ratio. Text at least 16 px, because it
  will be shown on slides and screen shares.
- Lightning gives one soft flash that fades out. No strobing.

### Code structure

- One `.h` / `.cpp` pair per component, in a `Nocturne/` folder: shared helpers (palette, maths,
  parameter binding), particles, sky, castle, mist, ground, bat (with separate files for the bat
  and the demon drawings), a wolf base class with `HowlingWolf` and `CrushingWolf`, and a `Scene`
  that lays them out on a 960 x 540 canvas, scales it to the window and runs one animation timer.
- Each creature is a real `juce::Component` that handles its own mouse events and only answers
  clicks on the creature itself (`hitTest`).
- Change the generated editor as little as possible: include the scene header, replace the slider
  members with one `nocturne::Scene scene { audioProcessor.apvts };`, add it and set the size in
  the constructor, and give it the editor's bounds in `resized()`. Leave `PhaustoParams.h` and the
  processor untouched.

### Technical constraints

- Compiles without warnings on JUCE 7, 8 and 9 (use `juce::FontOptions` on JUCE 8 and later).
- Light on the CPU: animate at 30 fps when idle and 60 fps while the user interacts, and render
  static layers (sky, moon, hills) once into images.
- Known JUCE pitfalls:
  - `Graphics::drawImage` uses the current brush opacity, so call `g.setOpacity (1.0f)` first.
  - Radial gradients get slow under any scale transform; for anything drawn every frame, prefer
    linear gradients or soft sprites rendered once.
  - Build symmetric shapes as one outline: mirrored sub-paths overlap with opposite winding and
    leave holes.
  - For a moonlit rim on overlapping parts, stroke first and fill on top, so only the outer
    silhouette is lit.

### Deliverables

- All new and modified files, complete, with no placeholders.
- The CMake lines that add the new sources.
- A short explanation of every mapping.

Go do something cool.
```

## Or build it up in three steps

The original was made in three short rounds. With a smaller model this often works better than the
one-shot version: get the scene right first, then push the art direction, then the structure.

**1. The brief**

```markdown
Attached are the files Phausto generated for my JUCE plugin (PhaustoParams.h, PluginEditor.h and
PluginEditor.cpp; the processor exposes `apvts`).

Instead of the sliders, I'd like an artfully designed editor: a night scene with a castle in the
middle, two bats and two wolves. The bats control the echo, one for the left chain and one for the
right chain, and at some point they transform into Dracula. The wolves control the transposer and
the bit crusher. The castle does nothing. Every mapping should show in how the creatures look and
move. Go do something cool.
```

**2. The art direction**

```markdown
I like it, but Dracula is not scary enough. I'd like his true form to be a winged demon: hulking
and hunched, horns, bat ears, huge crimson bat wings, hooked claws, glowing eyes, a fanged maw.
```

If you attach a reference image, ask for an original design in its spirit, not a copy of it.

**3. The structure**

```markdown
I'd prefer separate files for all the components, and only a minimal change to PluginEditor: it
should just include and host the scene.
```

## Why it works

- It starts from the experience (a scene with creatures), not from the parameter list.
- Every mapping is honest: the picture tells the truth about the sound. An echo that never dies
  turns undead; fewer bits means fewer pixels.
- It states what the model cannot guess: parameter IDs and ranges, JUCE versions, the file layout,
  and how much of the generated code may change.
- It asks for complete files and the build changes, so the result drops straight into the exported
  project.

## Adapting it to your plugin

- Replace the parameter table with the entries from your own `PhaustoParams.h`, and give each
  group of parameters one character.
- Keep the mapping rule: what you see changes when, and only when, what you hear changes.
- Keep the minimal-editor rule, so after a fresh export from Phausto you only re-apply a few lines.
