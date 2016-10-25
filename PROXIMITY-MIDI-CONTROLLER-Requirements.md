# PROXIMITY MIDI CONTROLLER Requirements


_Authors: Eric Bennett, Casey Montgomery, James Solonika, Charles Staffeld_

_Version: 1.0_

_Date: 10/24/2016_


## SUMMARY
### Background
Most electronic musical instruments are controlled by small motions such as knob-turns or button-pushes. Such actions tend to be neither as interesting to watch nor as expressive as, for example, a guitarist strumming or a drummer drumming (or a piper piping). Using hand gestures and arm motions to control musical instruments would allow more precise and expressive control of electronic instrument parameters. The theremin, an analog electronic instrument can be controlled by hand gestures, but it’s ability to interface with modern equipment is lacking and or restrictive. 


### Objective
Our objective is to update the Theremin-style analog instrument to contain digital features, mainly a MIDI output. This will allow it to expressively control all kinds of modern musical instruments and equipment.  


## NEED STATEMENTS
### Need
* Modular, simple design. 
* Intuitive interface which is simple enough for a novice musician to figure out in less than 10 minutes. 
* Connect to musical instruments through commonly used cables.
* Control musical instruments by movement of hand/body at some distance from sensor.

### Should
* Function in noisy (electromagnetic and acoustic) environments.
* Only require power that can be supplied by commonly available wall-wart power supplies.
* Allow for a variety of sensors to be used.
* Provide user feedback.
* Support 3 sensors for 3 dimensional sensing.

### May
* Can be dropped from 2 feet and survive.
* Connect to and control non-musical devices, such as lighting controls.


## REQUIREMENTS

### Functionality
* Robust sensor inputs - minimal to no manual calibration required after initial build.
* MIDI compatible outputs.
* Allow automatic range calibration.
* Allow user settable sensor MIDI mapping.


### Performance
* Be able to sense physical motion up to 3 feet away from the sensor. 


### Energy
* Operate using common musical equipment power supplies.


### Health & Safety
* Keep voltage and current levels safe for human contact. 
* Make sure all exposed edges and corners are not sharp enough to cut human skin. 


### Legal
* Comply with FCC frequency regulations.


### Operational
* Portable and easy to set up - should not require more than one person.


### Documentation
* For building the device, should explain why values were chosen.
* For use, should keep page count to a minimum ( <10 pages).
