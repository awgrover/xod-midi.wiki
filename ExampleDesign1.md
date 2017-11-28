# Examples (midi-example-1, midi-example-2):

These don't actually work. They are just for design ideas, I just built dumy "patches".

In each example, look at the "main". The other "patches" are the mockups for the midi library nodes.

# Notes

* I suspect performance is going to be a problem. XOD runs slow! MIDI stuff needs to react pretty quick to a message, and compute fast between messages (1 byte of midi takes about 300microseconds). Arduino serial output is buffered, so we can compute while a byte is being sent.
* The 'MIDI.read()' needs to be called often (~ once every 300microseconds). The serial buffer fills up in about 64char*1/(31250/10) seconds = .02 seconds (20ms). It doesn't take much for a XOD program to run too slow for that. Processing midi may be a problem.
* You might have noticed that I'm discussing performance optimizations with the developers. Some simple optimizations improves things, but won't really solve the XOD slow problem. More advanced things, which will take longer to get in place, could make XOD pretty competitive with traditional arduino code.
* FortySevenEffect's library already defaults to Serial1 on Arduino's with multiple hardware serial ports. On an UNO, the 'Serial' port will conflict with the usb connector. I haven't looked at how to use the MIDI shield with the library.
* Scratch has some midi blocks. They use "beats" rather than durations. That seems more artist friendly, maybe. But, that means somewhere, somebody has defined tempo and time-signature: another node? How would that relate to each note-on?
* XOD likes to set all ranges as 0..1 decimal numbers. E.g., the potentiometer node, LED, etc. Should we do that to the note-number? The velocity? Only for high-level nodes for non-midi experts?

# DESIGN IDEAS

## midi-example-1: One MIDI Serial Port

* The midi library needs to know what channel to listen to, and what serial port to use. If I don't supply a 'config' node, there is no way of specifying those (so you'd always get stuck with the default: Serial/Serial1, and OMNI listen). Maybe that's ok? But, there is no way to say "Use the default if there is no 'config' node, but when used, let a 'config' node set some stuff." At least, I can't think of a way.
* The midi library requires a 'read()' to be called as often as possible (actually, only fast enough to respond to the midi input messages, about 1 byte per 300microseconds). I've made this a separate node because there is an optimization in XOD for 'continous' nodes. But, this means the artist has to coordinate 'config' and 'read/thru' nodes. Which is bad. There's a pretty severe performance penalty if I try to include it in the 'config'.
* I built 3 ways of doing notes. The idea was to help the artist make fewer mistakes (keep note/channel together). But, I'm guessing that "duration" is natural when developing a midi program. Is there a common pattern that we should make into a node? Should we hide off-velocity except in the low-level nodes?
    * All in one: play for duration, naturally sequences.
    * All in one: manual start/stop, graph lines could get ugly.
    * separate note-on/note-off for low-level control. 
* I built a "name" to midi-note thing. F#4 is midi note 54. Good idea?
* To respond to note-messages, I built an all-in-one: you can set a filter on the note & channel, you get the message and a pulse for "on" or "off". I'm totally guessing that this is a useful pattern. But, it demonstrates a higher level concept.

## midi-example-2: Multiple MIDI Serial Ports

* We could do it with an "index". 0=Serial, 1=Serial1, 2=Serial2 etc. Not sure how SoftwareSerial fits into that.
    * Config needs that index.
    * Every other (midi) node needs that index. It can be set by the artist with constant-number, or setting the input, or calculating it.
    * The default could be 0.
    * We have to set the maximum number of serial ports (it may be possible to set it based on the hardware).
    * Will have some performance impact.
    * If the artist picks an unused index, the arduino will crash. I don't see an obvious way to prevent this.

* We could do it with the internal-object-address.
    * it's faster
    * we don't have to set the maximum number
    * The artist has to get the address from the config node output, and connect it to each midi node (messy lines!). Can't calculate to choose a port.
    * If they try to type the address, rather than connect to the config node, they will crash the arduino. (XOD doesn't have "objects" for in/out of nodes).