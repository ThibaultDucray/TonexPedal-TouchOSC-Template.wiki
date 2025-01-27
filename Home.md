# ToneX Pedal TouchOSC layout user guide

This is the documentation to use the ToneX Pedal TouchOSC layout.

# Installation

First, download and install TouchOSC for the needed platform on the [Hexler website](https://hexler.net/touchosc). TouchOSC looks and behaves the same on all classic platforms (Windows, MacOs, iOS, Android).

Then, download the latest version of the layout, open it into TouchOSC, and "run" it, which means click on the right arrow icon (looks like a "play" button), or Ctrl+E on the keyboard.

On the ToneX Pedal, adjust the MIDI parameters (and the MIDI channel). Then on the layout, in the upper right corner, adjust the MIDI channel to the one set on the ToneX Pedal.

# Overview



There are 3+1 sections in the screen:
1. Tonex Amplifier: this is where you tweak the parameters for gain, model volume, equalizer.
2. Tonex Pedalboard: this is where you adjust the parameters for the effects (noise gate, compressor, modulations, delays, reverbs).
3. Presets Manager: this tools allows you to store (save) and load the settings of the Pedalboard section.
4. The upper right corner shows some MIDI helping tools.

# Section 1: Tonex Amplifier

Adjust all parameters for the ToneX Model you're using:
* Gain: same as the Gain button of your pedal
* Model Volume: same as the parameter of the same name of your pedal
* Presence, Depth: same as the parameters of the same names of your pedal
* Equalizer, including:
  * Bass, Middle, Treble: same as the buttons of your pedal
  * Pre / Post toggle: where to put the equalizer in the signal chain (before or after the Tone Model)
  * Bass frequency, Middle frequency, Treble frequency, Mid Q: fine tuning of the equalizer, see ToneX Pedal documentation

**Warning:** these parameters are not read from the ToneX Pedal, they are here to avoid using the (sometimes) complex menu system of the pedal, and rely on a more friendly graphical interface.

# Section 2: Tonex Pedalboard

Here we go on a new philosophy of the ToneX Pedal: I consider the effects (noise gate, compressor, modulations, delays, reverbs) as a pedalboard, with pedals acting independently of the current Tone Model. It behaves just like it would on a real amp, with pedals before or after the amp.

First, the Pedalboard section includes the BPM setting (and a button for Tap Tempo).
Then it contains subsections described below.

## Noise Gate and Compressor

To turn on/off the Noise Gate, use the toggle button above its name. Just like on the real pedal, you can adjust the threshold, release and depth parameters.

To turn on/off the Compressor, use the toggle button above its name. The other toggle button lets you chose if you want it to be before (Pre) or after (Post) the amp. Just like on the real pedal, you can adjust the threshold, gain and attack parameters.

## Modulations

To turn on/off the Modulation effect, use the toggle button above its name. The other toggle button lets you chose if you want it to be before (Pre) or after (Post) the amp.

On the lower part of the Modulations subsection is a selector to chose between Chorus, Tremolo, Phaser, Flanger and Rotary.
Clicking on this selector will chose the effect and send a message to the ToneX Pedal, and also open the corresponding page in the middle of the section, allowing the parameters of the effect to be set.

Notice that you can set all parameters directly in the corresponding page, but the selection of the modulation effect is only affected by the selector in the bottom of the section.

## Delays

To turn on/off the Delay effect, use the toggle button above its name. The other toggle button lets you chose if you want it to be before (Pre) or after (Post) the amp.

On the lower part of the Modulations subsection is a selector to chose between Digital Delay and Tape Delay.
Clicking on this selector will chose the effect and send a message to the ToneX Pedal, and also open the corresponding page in the middle of the section, allowing the parameters of the effect to be set.

Notice that you can set all parameters directly in the corresponding page, but the selection of the delay effect is only affected by the selector in the bottom of the section.

## Reverbs

To turn on/off the Reverb effect, use the toggle button above its name. The other toggle button lets you chose if you want it to be after (Post) the amp, or after (Last) the complete signal chain.

On the lower part of the Reverbs subsection is a selector to chose between Spring 1, Spring 2, Spring 3, Spring 4, Room and Plate.
Clicking on this selector will chose the effect and send a message to the ToneX Pedal, and also open the corresponding page in the middle of the section, allowing the parameters of the effect to be set.

Notice that you can set all parameters directly in the corresponding page, but the selection of the delay effect is only affected by the selector in the bottom of the section.

# Section 3: Presets Manager

