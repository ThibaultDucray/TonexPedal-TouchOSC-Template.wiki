FAQ for ToneX Pedal TouchOSC layout

## I don't understand what it is...

Have a look at David's video: https://youtu.be/hb8BW53NyOc?si=kmQJ5nAfVDspSbs9
(thanks to him)

## Why not saving the "Amp section" in the presets?

Because that's not the way I use the pedal. For me, the pedal is an amp. And I consider the effects as a virtual pedal board.

## I'm lost with saving functions

I know. This is tricky to understand.

* **First** to know: the presets of the ToneX Pedal are not saved in anyway, neither are they read.
* **Second** to know: the TouchOSC layout is a ".tosc" file that has to be saved by itself if you want to find it in the same state after a relaunch of TouchOSC. Such as your good old Excel file where you count the sums you invested in guitar gear.
* **Third** to know: every time you modify something in the TouchOSC layout (even a simple parameter), you might be asked to save the file.
* **Fourth** to know: the "Save prst" button of the layout reads all parameters from the pedalboard section and adds them in a hidden text field somewhere in the layout. Thus, according to second and third points here, you'll have to save the TouchOSC layout file if you're happy with this preset.

## I'm lost with naming function

As said in the documentation page, TouchOSC does not allow to use the keyboard for text input. So, I created a system commonly found on old multieffect devices.

## Why can't we load the preset parameters from the current preset of ToneX Pedal?

This is a limitation of ToneX Pedal: you can't read the content from an external device. The ToneX software does it, using it's own protocol.

## What is the role of the "Auto load" toggle?

If you're happy with your presets and want to use them, toggle on this switch, and simply change the presets to apply them to the pedal, without having to click on the "Load preset" button.

## What is the "MIDI send all" button?

There are two cases for which this button is helpful:
* In the TouchOSC layout, when changing from one preset to another, only the new values of the preset are sent (via MIDI) to the pedal. To send all parameters (if needed because you also changed something on the pedal), use the "MIDI send all" button.
* If you changed the current patch of the pedal, nothing is sent to it (unless the "Auto MIDI send all" toggle is on). Thus, use the "MIDI send all" button.

## What is the "Auto MIDI send all" toggle?

When changing the current preset on your pedal (I'm talking about the pedal, not the TouchOSC layout presets), you might want to apply the current settings, because you love them (compressor, delay, reverb, whatever your current TouchOSC layout settings are). This toggle automatically sends all the parameters with no need to click on the "MIDI send all" button.

To use this feature, your pedal should be configured on "MIDI THRU MERGE".

## What are the MIDI messages on channel 5 made for?

This is the magic of TouchOSC: you can send messages (on channel 5) to:
* Select a preset: Program Change <preset_number>
* Load the preset (if not auto-loaded): Control Change 0 0
* MIDI send all: Control Change 0 1

This can be helpful if you want to control this TouchOSC layout with a MIDI footswitch.

## Why are you talking about bugs in the ToneX Pedal?

During the development of this layout I've discovered bugs in the ToneX Pedal:
* Adjusting the Threshold level of the Compressor via MIDI turns the compressor ON
* Adjusting the Mix of one of the Reverbs via MIDI turns the corresponding reverb ON
* Sending a hundred of MIDI messages with no delay makes the pedal reboot

There are workaround in the layout to avoid these bugs. If you find some more, just open an Issue in Github.

## Is it free?

This layout is free. TouchOSC is free on PC and Mac (but you might consider buying a license anyway), and not free on iPhone and Android.

## How can I help?

You're on Github, this is the open source world, you can participate to the project and improve the layout.

## How can I say thank you?

Thanks for asking!

Many ways:
* listen to our music, this will make me happy: https://walruspark.co/
* buy my Apple Watch metronome, this will make me happy also: https://tducray.fr/apps/metronom137/