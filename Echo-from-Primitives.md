<html><head></head><body><h1>Echo from Primitives</h1>
<p>Domenico Cipriani · 16 October 2026</p>
<p>Faust's <code>ef.echo</code> is one adder, one delay and one feedback loop. We read it in the standard library, rebuild it in Phausto from primitives, control it with the dry/wet mixer, and export it as a JUCE effect.</p>
<h2>At a glance</h2>
<p><strong>Split once, echo one path, sum them back.</strong></p>
<pre><code class="language-text">        +-------&gt; dry  * (1 - mix) -----------------+
        |                                           |
input --+ splitTo: &lt;:                               +--&gt; (+) --&gt; output
        |                                           |    mergeWith: :&gt;
        +--&gt; (+) -------+-----------&gt; wet  * mix ---+
              ^         |
              |         v
         * feedback &lt;-- @ (time * SR)

  The loop is WorkshopEcho: (+) ~ (@ * feedback).
  ~ sends the output back into (+), one sample later.
  mix is the EchoMix knob.
</code></pre>
<p>The echo is the loop in the box: <code>+</code> adds the input to its own delayed, scaled output. The mixer splits the input once and sums the dry and wet paths.</p>
<h2>Part 1 · Faust: read the standard library</h2>
<p>Every Faust program is blocks joined by five operators. These four definitions, as bundled with Phausto, use all five.</p>

Faust | Operator | What it does
-- | -- | --
A : B | sequence | A's outputs feed B's inputs
A , B | parallel | A and B side by side
A <: B | split | A's outputs are copied to B's inputs
A :> B | merge | A's outputs are summed into B's inputs
A ~ B | recursion | B's output goes back into A's first input, one sample later


<p>Two rules:</p>
<ol>
<li>Combine boxes: send <code>asBox</code> to wires, sliders and numbers before you combine them.</li>
<li>A string of Faust code becomes a box with <code>asBox</code>. That is how we get <code>@</code>.</li>
</ol>
<p>Print it (Cmd+P, or Ctrl+P on Linux and Windows) on any box to see its Faust code. Try it on <code>Wire new asBox + Wire new asBox</code>: two wires into <code>+</code>, Faust's adder.</p>
<p>In the Playground, evaluate each block whole. Every <code>asDsp</code> uses up the boxes it was built from, so each new DSP needs fresh ones. Stop the sound with <code>dsp stop; destroy.</code> before the next block.</p>
<h2>Steps 1 to 3 · From delay line to echo</h2>
<h3>Step 1 · A test sound</h3>
<pre><code class="language-smalltalk">source := Djembe new trigger: (Pulsen new period: 1).
dsp := source stereo asDsp.
dsp init; start.
</code></pre>
<p>A drum hit every second.</p>
<h3>Step 2 · The delay line</h3>
<pre><code class="language-smalltalk">time := PhHSlider new label: 'EchoTime' values: #( 0.3 0.01 1 0.01 ).
delayLine := Wire new asBox , (time asBox * PhSampleRate new)
	connectTo: 'process = @;' asBox.
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source asBox connectTo: delayLine) stereo asDsp.
dsp init; start.
dsp openSliderFor: 'EchoTime'.
</code></pre>
<p>Each hit now arrives 0.3 s late, and that is all you hear. <code>@</code> takes two inputs: the signal, and the delay in samples (seconds times the sample rate).</p>
<h3>Step 3 · Close the loop</h3>
<pre><code class="language-smalltalk">time := PhHSlider new label: 'EchoTime' values: #( 0.3 0.01 1 0.01 ).
feedback := PhHSlider new label: 'EchoFeedback' values: #( 0.5 0 0.95 0.01 ).
delayLine := Wire new asBox , (time asBox * PhSampleRate new)
	connectTo: 'process = @;' asBox.
echo := (Wire new asBox + Wire new asBox) ~ (delayLine * feedback asBox).
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source asBox connectTo: echo) stereo asDsp.
dsp init; start.
</code></pre>
<p><code>Wire new asBox + Wire new asBox</code> is an adder with two inputs. <code>~</code> feeds the delayed, scaled output back into its first input, and the drum goes into the second. That is <code>+ ~ (delay * feedback)</code>, the same graph as <code>ef.echo</code>: a repeat every 0.3 s plus one sample (the <code>~</code>), each half as loud as the last at feedback 0.5. Keep feedback below 1.</p>
<h2>Step 4 · A unit generator</h2>
<p>To patch the echo with <code>=&gt;</code>, put it in the mixer and export it, make it a class. In the System Browser, create it and accept with Cmd+S (Ctrl+S):</p>
<pre><code class="language-smalltalk">PhMonoEffect &lt;&lt; #WorkshopEcho
	slots: { #time . #feedback };
	tag: 'Effects';
	package: 'ADC-Workshop'
</code></pre>
<p><code>PhMonoEffect</code> brings an <code>input</code> (a wire by default) and makes <code>=&gt;</code> patch into it. Add two methods:</p>
<pre><code class="language-smalltalk">initialize

	super initialize.
	time := PhHSlider new
		label: self label , 'Time'
		values: #( 0.3 0.01 1 0.01 ).
	feedback := PhHSlider new
		label: self label , 'Feedback'
		values: #( 0.5 0 0.95 0.01 )
</code></pre>
<pre><code class="language-smalltalk">asBox

	| delayLine loop |
	delayLine := Wire new asBox , (time asBox * PhSampleRate new)
		connectTo: 'process = @;' asBox.
	loop := (Wire new asBox + Wire new asBox) ~ (delayLine * feedback asBox).
	^ self input asBox connectTo: loop
</code></pre>
<p>The labels follow Phausto's convention, class name plus parameter: <code>WorkshopEchoTime</code> and <code>WorkshopEchoFeedback</code>. Try it:</p>
<pre><code class="language-smalltalk">source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source =&gt; WorkshopEcho new) stereo asDsp.
dsp init; start.
</code></pre>
<h2>Step 5 · Control it with the dry/wet mixer</h2>
<pre><code class="language-smalltalk">mixer := DryWetMonoMixer new fx: WorkshopEcho new.
mixer wetAmount: #EchoMix.
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source =&gt; mixer) stereo asDsp.
dsp init; start.
dsp openSliderFor: 'EchoMix'.
</code></pre>
<p><code>wetAmount: #EchoMix</code> renames the knob, and a number sets its value (<code>mixer wetAmount: 0.5</code>). At 0 you hear the dry drum, at 1 the echo alone (it still starts with the hit, like <code>ef.echo</code>). <code>fx:</code> accepts mono effects only.</p>
<p>Inside, the mixer is the split from Part 1. The same graph by hand:</p>
<pre><code class="language-smalltalk">mix := PhHSlider new label: 'EchoMix' values: #( 0.3 0 1 0.001 ).
dry := Wire new asBox * (1 asBox - mix asBox).
wet := (Wire new asBox =&gt; WorkshopEcho new) asBox * mix asBox.
mixer := (Wire new asBox splitTo: dry , wet) mergeWith: Wire new asBox.
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source asBox connectTo: mixer) stereo asDsp.
dsp init; start.
</code></pre>
<p><code>splitTo:</code> copies the one input to both paths and <code>mergeWith:</code> sums them: <code>_ &lt;: *(1-w), (FX : *(w)) :&gt; _</code>.</p>
<h2>Step 6 · Export it</h2>
<pre><code class="language-smalltalk">mixer := DryWetMonoMixer new fx: WorkshopEcho new.
mixer wetAmount: #EchoMix.
dsp := (Wire new =&gt; mixer) asDsp.
dsp numberOfInputs.
dsp export2JuceWithName: 'WorkshopEcho' type: PhEffectPluginType new.
</code></pre>
<p><code>Wire new</code> is the plugin's audio input. Print it on <code>dsp numberOfInputs</code>: it answers 1, one input split into dry and wet. Then build it from <code>Documents/faust2Juce/WorkshopEcho</code>:</p>
<pre><code class="language-sh">cmake -P build.cmake
</code></pre>
<p>The first build downloads JUCE and takes a few minutes. With a local JUCE, from the workshop USB stick for example: <code>cmake -DJUCE_PATH=/path/to/JUCE -P build.cmake</code>.</p>
<p>The plugin has three parameters: EchoMix, WorkshopEchoTime and WorkshopEchoFeedback. A stereo input is averaged to mono, and the echo plays on both sides.</p>
<h2>Exercises</h2>
<ol>
<li><strong>Glide the time.</strong> In <code>asBox</code>, smooth the knob: <code>time asBox smoo * PhSampleRate new</code>. It will not compile, because Faust cannot prove the delay stays positive. Clamp it the way <code>de.delay</code> does: <code>((time asBox smoo * PhSampleRate new) max: 0) min: 192000</code>.</li>
<li><strong>Darken the repeats.</strong> Put a lowpass in the loop: <code>(delayLine * feedback asBox) connectTo: 'import("stdfaust.lib"); process = fi.lowpass(1, 3000);' asBox</code>.</li>
<li><strong>A/B it.</strong> Set WorkshopEchoTime to 0.5 and compare with <code>source =&gt; PhEcho new</code>, Phausto's wrapper of <code>ef.echo</code>. They should sound the same.</li>
</ol>
<p>Sources: <a href="https://github.com/lucretiomsp/phausto">Phausto</a> · <a href="https://github.com/grame-cncm/faustlibraries">Faust libraries</a> · <a href="https://faustide.grame.fr/">Faust IDE</a></p></body></html># Echo from Primitives

Domenico Cipriani · 16 October 2026

Faust's `ef.echo` is one adder, one delay and one feedback loop. We read it in the standard library, rebuild it in Phausto from primitives, control it with the dry/wet mixer, and export it as a JUCE effect.

## At a glance

**Split once, echo one path, sum them back.**

```text
        +-------> dry  * (1 - mix) -----------------+
        |                                           |
input --+ splitTo: <:                               +--> (+) --> output
        |                                           |    mergeWith: :>
        +--> (+) -------+-----------> wet  * mix ---+
              ^         |
              |         v
         * feedback <-- @ (time * SR)

  The loop is WorkshopEcho: (+) ~ (@ * feedback).
  ~ sends the output back into (+), one sample later.
  mix is the EchoMix knob.
```

The echo is the loop in the box: `+` adds the input to its own delayed, scaled output. The mixer splits the input once and sums the dry and wet paths.

## Part 1 · Faust: read the standard library

Every Faust program is blocks joined by five operators. These four definitions, as bundled with Phausto, use all five.

| Faust | Operator | What it does |
| --- | --- | --- |
| `A : B` | sequence | A's outputs feed B's inputs |
| `A , B` | parallel | A and B side by side |
| `A <: B` | split | A's outputs are copied to B's inputs |
| `A :> B` | merge | A's outputs are summed into B's inputs |
| `A ~ B` | recursion | B's output goes back into A's first input, one sample later |

Primitives: `_` passes a signal, `!` cuts it, `+ - * /` do arithmetic, `@` delays by n samples, `hslider` is a parameter.

### `fi.pole`: a one-pole filter

```faust
pole(p) = + ~ *(p);
```

The output comes back through `*(p)` and is added to the input: `y[n] = x[n] + p·y[n-1]`. `*(p)` is `*` with one input already filled in.

### `de.delay`: a delay line

```faust
delay(n,d,x) = x @ min(n, max(0,d));
```

Just `@`, with the delay clamped between 0 and n samples. Faust must know the longest delay to allocate its memory.

### `ef.echo`: the echo

```faust
echo(maxDuration,duration,feedback) = +~de.delay(maxDel,del)*feedback
with{
  maxDel = ma.SR*maxDuration;
  del = ma.SR*duration;
};
```

It is `fi.pole` with a long delay in the loop: `+ ~ (delay * feedback)`. `ma.SR` turns seconds into samples. Listen to it from a Playground:

```smalltalk
dsp := DSP create: 'import("stdfaust.lib");
process = ba.pulse(44100) : ef.echo(1, 0.3, 0.5) <: _,_;'.
dsp init; start.
```

`ba.pulse(44100)` clicks once a second, and `<: _,_` sends the mono echo to both speakers. Stop it with `dsp stop; destroy.`

### `ef.dryWetMixer`: the control

```faust
out(wg, dg) = si.bus(N) <: wet(wg), dry(dg) :> si.bus(N);
```

The input is split once (`<:`), wet and dry run side by side (`,`), and they are summed (`:>`). For one channel it reads `_ <: *(1-w), (FX : *(w)) :> _`.

Why split? Every `_` that is not split is a new input. `_*(1-w) + (_ : FX)*w` compiles to a program with two inputs, so the dry path and the effect hear different channels.

Paste any of these into the [[Faust IDE](https://faustide.grame.fr/)](https://faustide.grame.fr) to see its block diagram.

## Part 2 · Phausto: the primitives

Phausto speaks the same algebra on boxes.

| Faust | Phausto |
| --- | --- |
| `_` | `Wire new asBox` |
| `A : B` | `a connectTo: b` |
| `A , B` | `a , b` |
| `A <: B` | `a splitTo: b` |
| `A :> B` | `a mergeWith: b` |
| `A ~ B` | `a ~ b` |
| `+ - * /` | `+ - * /` |
| `hslider` | `PhHSlider new label: 'Name' values: #( init min max step )` |
| `ma.SR` | `PhSampleRate new` |
| `@` | `'process = @;' asBox` |

Two rules:

1. Combine boxes: send `asBox` to wires, sliders and numbers before you combine them.
2. A string of Faust code becomes a box with `asBox`. That is how we get `@`.

Print it (Cmd+P, or Ctrl+P on Linux and Windows) on any box to see its Faust code. Try it on `Wire new asBox + Wire new asBox`: two wires into `+`, Faust's adder.

In the Playground, evaluate each block whole. Every `asDsp` uses up the boxes it was built from, so each new DSP needs fresh ones. Stop the sound with `dsp stop; destroy.` before the next block.

## Steps 1 to 3 · From delay line to echo

### Step 1 · A test sound

```smalltalk
source := Djembe new trigger: (Pulsen new period: 1).
dsp := source stereo asDsp.
dsp init; start.
```

A drum hit every second.

### Step 2 · The delay line

```smalltalk
time := PhHSlider new label: 'EchoTime' values: #( 0.3 0.01 1 0.01 ).
delayLine := Wire new asBox , (time asBox * PhSampleRate new)
	connectTo: 'process = @;' asBox.
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source asBox connectTo: delayLine) stereo asDsp.
dsp init; start.
dsp openSliderFor: 'EchoTime'.
```

Each hit now arrives 0.3 s late, and that is all you hear. `@` takes two inputs: the signal, and the delay in samples (seconds times the sample rate).

### Step 3 · Close the loop

```smalltalk
time := PhHSlider new label: 'EchoTime' values: #( 0.3 0.01 1 0.01 ).
feedback := PhHSlider new label: 'EchoFeedback' values: #( 0.5 0 0.95 0.01 ).
delayLine := Wire new asBox , (time asBox * PhSampleRate new)
	connectTo: 'process = @;' asBox.
echo := (Wire new asBox + Wire new asBox) ~ (delayLine * feedback asBox).
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source asBox connectTo: echo) stereo asDsp.
dsp init; start.
```

`Wire new asBox + Wire new asBox` is an adder with two inputs. `~` feeds the delayed, scaled output back into its first input, and the drum goes into the second. That is `+ ~ (delay * feedback)`, the same graph as `ef.echo`: a repeat every 0.3 s plus one sample (the `~`), each half as loud as the last at feedback 0.5. Keep feedback below 1.

## Step 4 · A unit generator

To patch the echo with `=>`, put it in the mixer and export it, make it a class. In the System Browser, create it and accept with Cmd+S (Ctrl+S):

```smalltalk
PhMonoEffect << #WorkshopEcho
	slots: { #time . #feedback };
	tag: 'Effects';
	package: 'ADC-Workshop'
```

`PhMonoEffect` brings an `input` (a wire by default) and makes `=>` patch into it. Add two methods:

```smalltalk
initialize

	super initialize.
	time := PhHSlider new
		label: self label , 'Time'
		values: #( 0.3 0.01 1 0.01 ).
	feedback := PhHSlider new
		label: self label , 'Feedback'
		values: #( 0.5 0 0.95 0.01 )
```

```smalltalk
asBox

	| delayLine loop |
	delayLine := Wire new asBox , (time asBox * PhSampleRate new)
		connectTo: 'process = @;' asBox.
	loop := (Wire new asBox + Wire new asBox) ~ (delayLine * feedback asBox).
	^ self input asBox connectTo: loop
```

The labels follow Phausto's convention, class name plus parameter: `WorkshopEchoTime` and `WorkshopEchoFeedback`. Try it:

```smalltalk
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source => WorkshopEcho new) stereo asDsp.
dsp init; start.
```

## Step 5 · Control it with the dry/wet mixer

```smalltalk
mixer := DryWetMonoMixer new fx: WorkshopEcho new.
mixer wetAmount: #EchoMix.
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source => mixer) stereo asDsp.
dsp init; start.
dsp openSliderFor: 'EchoMix'.
```

`wetAmount: #EchoMix` renames the knob, and a number sets its value (`mixer wetAmount: 0.5`). At 0 you hear the dry drum, at 1 the echo alone (it still starts with the hit, like `ef.echo`). `fx:` accepts mono effects only.

Inside, the mixer is the split from Part 1. The same graph by hand:

```smalltalk
mix := PhHSlider new label: 'EchoMix' values: #( 0.3 0 1 0.001 ).
dry := Wire new asBox * (1 asBox - mix asBox).
wet := (Wire new asBox => WorkshopEcho new) asBox * mix asBox.
mixer := (Wire new asBox splitTo: dry , wet) mergeWith: Wire new asBox.
source := Djembe new trigger: (Pulsen new period: 1).
dsp := (source asBox connectTo: mixer) stereo asDsp.
dsp init; start.
```

`splitTo:` copies the one input to both paths and `mergeWith:` sums them: `_ <: *(1-w), (FX : *(w)) :> _`.

## Step 6 · Export it

```smalltalk
mixer := DryWetMonoMixer new fx: WorkshopEcho new.
mixer wetAmount: #EchoMix.
dsp := (Wire new => mixer) asDsp.
dsp numberOfInputs.
dsp export2JuceWithName: 'WorkshopEcho' type: PhEffectPluginType new.
```

`Wire new` is the plugin's audio input. Print it on `dsp numberOfInputs`: it answers 1, one input split into dry and wet. Then build it from `Documents/faust2Juce/WorkshopEcho`:

```sh
cmake -P build.cmake
```

The first build downloads JUCE and takes a few minutes. With a local JUCE, from the workshop USB stick for example: `cmake -DJUCE_PATH=/path/to/JUCE -P build.cmake`.

The plugin has three parameters: EchoMix, WorkshopEchoTime and WorkshopEchoFeedback. A stereo input is averaged to mono, and the echo plays on both sides.

## Exercises

1. **Glide the time.** In `asBox`, smooth the knob: `time asBox smoo * PhSampleRate new`. It will not compile, because Faust cannot prove the delay stays positive. Clamp it the way `de.delay` does: `((time asBox smoo * PhSampleRate new) max: 0) min: 192000`.
2. **Darken the repeats.** Put a lowpass in the loop: `(delayLine * feedback asBox) connectTo: 'import("stdfaust.lib"); process = fi.lowpass(1, 3000);' asBox`.
3. **A/B it.** Set WorkshopEchoTime to 0.5 and compare with `source => PhEcho new`, [Phausto](https://github.com/lucretiomsp/phausto)'s wrapper of `ef.echo`. They should sound the same.

Sources: [Phausto](https://github.com/lucretiomsp/phausto) · [[Faust libraries](https://github.com/grame-cncm/faustlibraries)](https://github.com/grame-cncm/faustlibraries) · [[Faust IDE](https://faustide.grame.fr/)](https://faustide.grame.fr)