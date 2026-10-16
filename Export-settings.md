<html><head></head><body><h1>Export settings</h1>
<p>Set these once in a Playground before your first export. They are kept when you save the image.</p>
<h2>Export folder</h2>
<p>Each plugin becomes a JUCE project in <code>~/Documents/phausto2juce/&lt;name&gt;/</code>, where <code>&lt;name&gt;</code> is the name you pass to <code>export2JuceWithName:</code>.</p>
<p>To export somewhere else:</p>
<pre><code class="language-smalltalk">DSP juceExportFolder: FileLocator home / 'Plugins'.

"or any absolute path"
DSP juceExportFolder: '/Volumes/Work/Plugins' asFileReference.
</code></pre>
<p>Inspect <code>DSP juceExportFolder</code> to see the current folder. Use <code>DSP juceExportFolder: nil</code> to go back to the default.</p>
<h2>Manufacturer name</h2>
<p>Plugins are signed <code>Phausto</code> until you set your own name. Set it, so your plugins don't clash with other participants' plugins in a DAW:</p>
<pre><code class="language-smalltalk">PhPluginIdentity companyName: 'Your Name'.
</code></pre>
<p>The exporter derives from it the codes a host uses to tell plugins apart. For <code>'Your Name'</code> and a plugin exported as <code>'SquidVerb'</code>:</p>

Field | Value
-- | --
Manufacturer code | Your
Plugin code | Squi
Bundle id | com.yourname.squidverb


<p>The manufacturer code is the first four letters of your name, and the plugin code the first four letters of the plugin name. Pick a name that starts differently from your neighbours'. Use <code>PhPluginIdentity companyName: nil</code> to go back to <code>Phausto</code>.</p>
<p>If you change the name after a build, your DAW sees a new plugin and the old build stays installed. Rescan, and remove the old copy if both show up.</p></body></html>