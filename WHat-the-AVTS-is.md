# APVTS and PhaustoParams.h

## What the APVTS is

`juce::AudioProcessorValueTreeState` (APVTS) is the JUCE class that owns the parameters of a plugin. It connects three parts of the plugin:

- **Host:** lists and automates the parameters, and saves them with the session.
- **UI:** widgets connect through attachments, so a slider and its parameter follow each other.
- **Audio thread:** reads each value through a `std::atomic<float>*`, without locks.

The APVTS receives its parameter list once, as a `ParameterLayout`, when it is constructed.

## What PhaustoParams.h holds

`PhaustoParams.h` describes that list. It is regenerated on every export and should not be edited by hand.

- `Descriptor`: the fields of one parameter.
- `table`: one `Descriptor` per parameter.
- `count`: the number of parameters.
- `createLayout()`: builds the `ParameterLayout` from `table`. Buttons and checkboxes become `AudioParameterBool`; all other controls become `AudioParameterFloat`.

```cpp
// id, faustPath, label, min, max, def, step, isToggle
{ "sea", "/MyApp/sea", "sea", 0.0f, 1.0f, 0.5f, 0.01f, false },
```

`id` is the Faust short name, and `faustPath` is the full Faust address of the control.

## How it is generated

1. `DSP >> getJSON` returns the JSON description of the DSP.
2. `PhParameterSet` collects the controls, sorts them by address so the file stays byte-stable, and fails on duplicate IDs, because the APVTS would keep only the first.
3. `hostParametersFor:` removes what a host must not write: meters and, for synths, `freq`, `gate` and `gain`, which MIDI drives.
4. `DSP >> asPhaustoParamsHeaderFrom:for:` writes the header.

## How it is used

- **Processor:** builds the APVTS from `createLayout()`, caches one atomic pointer per row, and copies the values into Faust on every block.
- **Default editor:** loops over `table` and attaches a rotary slider or a toggle button to each `id`.
- **Custom UI:** attaches its widgets to the same IDs through `audioProcessor.apvts`.
- **Session state:** saved and restored through the APVTS.

Every part reads the same table, so the parameter list exists in one place.