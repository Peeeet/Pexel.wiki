APC 40 Mark 2

Until convinced otherwise, I am going to use MIDI In and not MIDI In Map.

Comp will be Container, mostly for visual feedback of MIDI status

Each Container will be a "bank".  It will get it's bank number (MIDI Channel number) from me.digits

# MIDI In
Options:
* MIDI In is inside Container?
  * more portable?
* MIDI In gets connected to only input of Container
  * more backward compatible?

# Outs
should probably be individual Out CHOP for each function?
* Out 6 - Knob
* Out 5 - Clips (includes 5 clip buttons and clip stop?)
  * these may need to keep original MIDI name for feedback later?
  * or feedback / button mode is built into this COMP?
* Out 4 - DevKnobs
* Out 3 - DevButtons
* Out 2 - Buttons
* Out 1 - Fader

# Clip Buttons
color coding - maybe based on connected module?

can make some be grouped? up to 2 groups (only way to split 5 buttons...)?

toggle or momentary (or "radio" for grouped mode...)

# Master Section
probably a couple COMPs...

# MIDI Commands Reference

Can use either:

`op('midiout1').send(0xF0, ..., 0xF7)` or

`op('midiout1').sendExclusive(...)`

Magic Packet:

* Default Mode (Device Controls Banking):



`

    op('midiout1').send(0xF0, 0x47, 0x00, 0x29, 0x60, 0x00, 0x04, 0x40, 0x00, 0x00, 0x00, 0xF7)
    Decimal Equivs =     240    71     0    41    96     0     4    64     0     0     0   247 









| header               |   a   |  B    |  C    |  D    |  E    |  F    |  G    |   H   |  I    |  J    |   K   |   L  | M |
| ------------------ | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ---- | --- |
| op('midiout1').send( | 0xF0, | 0x47, | 0x00, | 0x29, | 0x60, | 0x00, | 0x04, | 0x40, | 0x00, | 0x00, | 0x00, | 0xF7 | ) |
| Decimal Equivs =     |  240  |   71  |    0  |   41  |   96  |    0  |    4  |   64  |    0  |    0  |    0  |  247 |   |





* No Banking:

`op('midiout1').sendExclusive(0x47, 0x00, 0x29, 0x60, 0x00, 0x04, 0x41, 0x00, 0x00, 0x00)`

* No Banking or LED Feedback:

`op('midiout1').sendExclusive(0x47, 0x00, 0x29, 0x60, 0x00, 0x04, 0x42, 0x00, 0x00, 0x00)`





