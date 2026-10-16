# Export settings

Set these once in a Playground before your first export. They are kept when you save the image.

## Export folder

Each plugin becomes a JUCE project in `~/Documents/phausto2juce/<name>/`, where `<name>` is the name you pass to `export2JuceWithName:`.

To export somewhere else:

```smalltalk
DSP juceExportFolder: FileLocator home / 'Plugins'.

"or any absolute path"
DSP juceExportFolder: '/Volumes/Work/Plugins' asFileReference.
```

Inspect `DSP juceExportFolder` to see the current folder. Use `DSP juceExportFolder: nil` to go back to the default.

## Manufacturer name

Plugins are signed `Phausto` until you set your own name. Set it, so your plugins don't clash with other participants' plugins in a DAW:

```smalltalk
PhPluginIdentity companyName: 'Your Name'.
```

The exporter derives from it the codes a host uses to tell plugins apart. For `'Your Name'` and a plugin exported as `'SquidVerb'`:

| Field | Value |
|---|---|
| Manufacturer code | `Your` |
| Plugin code | `Squi` |
| Bundle id | `com.yourname.squidverb` |

The manufacturer code is the first four letters of your name, and the plugin code the first four letters of the plugin name. Pick a name that starts differently from your neighbours'. Use `PhPluginIdentity companyName: nil` to go back to `Phausto`.

If you change the name after a build, your DAW sees a new plugin and the old build stays installed. Rescan, and remove the old copy if both show up.