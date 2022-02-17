The TeensyWinkeyEmulator is a CW keyer sketch for microcontrollers, such as Arduinos or Teensies. It can make use of the CWKeyerShield library and in this case provides a very low-latency keyer. The Teensy then shows up at the host computer as three independent interfaces, namely

- a sound card with stereo input and stereo output
- a MIDI device
- a serial device

Use can route the RX audio to the sound card and can then attach a headphone to the CW Keyer and hear the RX audio. The CW side tone is then mixed with the audio as to have low latencies.

The keyer can send MIDI messages that can be processed in an SDR console program (CW Key-Down and Key-Up events, PTT on/off events). The SDR console can also be informed about the side tone frequency  and the CW speed. In addition, CW Key-Up/Down and PTT on/off states are available through digital outputs (via opto-couplers to the CW/PTT jack at the KeyerShield).

The Keyer can communicate with host programs that use the (K1EL) WinKey protocol, such as logbook or contest programs.
The Keyer implements a subset of the K1EL protocol. For example, it has no support for push-buttons, and programming with a paddle. If you need this, run the K3NG WinKey clone instead.