Faust and Phausto describe the same thing: block diagrams of audio signals. Phausto embeds the Faust compiler in Pharo, so both can be used in the same project, and even in the same DSP. Each one is better at a different job.

## Faust: writing the DSP

- **Algorithms from primitives.** Filters, delays and feedback loops take one line each: `_` is a wire, `@(n)` a delay of n samples, `*(g)` a gain and `~` a feedback loop.
- **The standard library.** More than a thousand documented functions: oscillators, filters, reverbs, physical models.
- **Existing code.** Code from the Faust examples, the community or the [Faust IDE](https://faustide.grame.fr) runs in Phausto as it is.

## Phausto: playing and shipping it

- **Patching.** Ready-made unit generators connect with `=>`, like cables on a modular synth.
- **Live work.** A DSP compiles and plays inside the running image, and its parameters change while it plays. CoypuIDE gives every parameter a slider.
- **Structure.** Classes, blocks and collections organise large patches and make them reusable.
- **Export.** One message turns a DSP into a JUCE plugin project. Phausto also exports to Cmajor and Bela.

Phausto can also build a DSP from primitives (`Wire`, `connectTo:`, `splitTo:`, `mergeWith:`, `~`), but the same algorithm takes about twice as many lines as in Faust.

## Combining them

### A whole program: `DSP create:`

`DSP create:` compiles a string of Faust code into a DSP that plays inside Pharo. In a Playground:

```smalltalk
code := 'import("stdfaust.lib");
time = hslider("time", 0.3, 0.05, 1, 0.01);
process = ba.pulsen(1, ma.SR) : pm.djembe(60, 0.3, 0.4, 1) : ef.echo(1, time, 0.5) <: _, _;'.
dsp := DSP create: code.
dsp init; start.
dsp openSliderFor: 'time'.
```

A djembe plays once a second through an echo, and the slider changes the echo time while it plays. `dsp stop; destroy.` ends it.

### Export it to JUCE

A DSP made with `DSP create:` does not store its Faust code, so `generatedCode:` sets it before the export:

```smalltalk
code := 'import("stdfaust.lib"); process = ef.echo(1, 0.3, 0.5);'.
dsp := DSP create: code.
dsp generatedCode: code.
dsp export2JuceWithName: 'Echo' type: PhEffectPluginType new.
```

### A single block: `asBox`

`asBox` turns a string of Faust code into a box that patches with Phausto unit generators:

```smalltalk
echo := 'import("stdfaust.lib"); process = ef.echo(1, 0.3, 0.5);' asBox.
drum := Djembe new trigger: (Pulsen new period: 1).
dsp := (drum asBox connectTo: echo) stereo asDsp.
dsp init; start.
```

## Rule of thumb

Write the algorithm in Faust. Play, tweak and export it with Phausto.
