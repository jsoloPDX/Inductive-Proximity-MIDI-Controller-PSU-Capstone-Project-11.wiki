**Inductive Proximity MIDI Controller:**

This device would use large inductive coils as part of an LC filter to sense proximity and turn that information into MIDI data (like pitch, volume, and filter effects) which can be used to control musical instruments like synthesizers and drum machines. An AC signal will be generated at some frequency and sent VIA a cable to the LC proximity sensor filter. The coils will attenuate the signal based on the inductance of the coil. The returning signal will be compared to the original and the difference will be interpreted as a proximity value by a microcontroller(likely of the ATMEGA variety). The Microcontroller will organize, process, and convert that information into MIDI data, which will be sent to a MIDI capable device VIA a standard MIDI or USB MIDI connector. There is some room for automation as far as built in “calibration” sequences to adjust the sensitivity of the coils. The device will be somewhat modular in design and construction, which will allow for expansion of the variety of proximity sensors used and versatility of output signals.

**MIDI LED Controller:**

The purpose of this device is to control a simple LED light show for musical performances with MIDI data. The RGB LED lights would be organized in bars with certain MIDI keyboard notes associated with positions on the LED bar and MIDI velocity mapped to color temperature or intensity (dependent on the user's settings). The bars would run on rechargeable batteries and the control data would be sent over some wireless protocol like WIFI or Bluetooth from a “MIDI hub” which collected the MIDI data through a standard MIDI jack or USB MIDI. 

**Solenoid Drum Robot:**

This device would use MIDI data to control mechanized drum sticks in order to play mechanized drums. The input would be a standard MIDI jack, with the option of supporting USB MIDI if the project requirements are finished early. The processor (likely of the ATMEGA variety), would interpret the MIDI commands from the input and use these commands to control actuators (solenoids, and possibly motors) in order to play on a real drum kit. Our demonstration could include live playing of a MIDI keyboard, and/or a pre-recorded MIDI track. 

**FFT Pedal (FFT To Data Gateway):**

This would take a sound input (live or pre-recorded) and use the FFT to get the frequency spectrum. The processor would then control actuators in order to display the frequency spectrum. One idea would be to control a basic musical instrument (string and hammer per frequency bin), which could end up like a crude musical harmony device. If the base design were completed in a timely manner, an interesting application of the device would be to have the output actuate a couple of octaves on a piano in order to provide an algorithmic real-time musical accompaniment to a live or pre-recorded piece of music.

![](http://i.imgur.com/FEFmixm.png)