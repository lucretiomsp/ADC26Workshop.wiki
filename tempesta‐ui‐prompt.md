I made an audio effect plugin with Pharo(and Phausto) and exported it to JUCE. I've attached PhaustoParams.h, PluginEditor.h and PluginEditor.cpp. Replace the generic editor with a custom UI called Tempesta, and don't change anything else in my project.

The idea: a seascape you play like an instrument, following Ge Wang's Artful Design. No knobs, no faders, nothing that looks like a control. The whole window is an animated painting of a sailboat at sea, with a sun in the sky and changing weather. What you see and what you hear must always agree. Make it beautiful, and make your own design choices.

The controls (the ids are in PhaustoParams.h):
- Drag the boat up and down: PhTransposeShift, in whole semitones.
- Drag the boat left and right: the size and character of the reverb, with GreyHoleSize, GreyHoleEarlyDiff, GreyHoleModDepth and GreyHoleModFreq.
- Click: PhBitCrusher goes one step harder, the sun moves and the storm grows, with more DryWetMonoMixerWetAmount, GreyHoleDecayTime, GreyHoleFeedback and GreyHoleDamp. After the hardest step, the next click clears the sky and starts again.
- Add one more gesture if you have a good idea.

Sound limits:
- Stop the clicks at 4 bits, because 2 bits can make the wet sound go silent.
- Keep GreyHoleFeedback at 0.7 or less in the storm, so a loud loop doesn't clip.
- Keep GreyHoleDamp below 1, because at 1 the reverb goes silent.
- GreyHoleDecayTime above 1.3 changes nothing.

The code:
- Safe C++17 that compiles on macOS and Windows with JUCE 8 or 9.
- Connect every control with a juce::ParameterAttachment, using its begin and end gesture calls, so my DAW records automation.
- The picture reads the parameter values, so automation and saved sessions move it too.
- No manual memory management, and nothing that can crash when the window closes or while the DAW automates a parameter.
- Keep it light on the CPU.

How to answer: I don't know C++, so give me complete files, never snippets. Send one file per reply, then wait until I say "next". At the end, tell me where each file goes and how to rebuild. If I paste a compiler error, send the complete corrected file.