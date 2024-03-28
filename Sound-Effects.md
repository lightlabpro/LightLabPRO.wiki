Press “Add Sound Effect” to add a sound component to the light gameobject.

It has many options from the Audio Source component, such as: 
* Audio Clip (load audio clip you want played)
* Play on Awake: sound starts when gameobject is enabled
* Loop: sound repeats when clip reaches the end
* Mute: stops audio playback
* Volume: select intensity of audio clip
* Rolloff Mode: Select how sound behaves and decays in relation to the Audio Listener
* Min and Max distance: limit how close and how far from the source the audio is played. This works in correlation to the Rolloff Mode which makes the sound intensity vary according to Audio Listener position

Light Lab PRO settings:
* Sync with Light Intensity: Audio volume/intensity is set according to light intensity to simulate a more realistic sound effect.
* Compensation Volume: if light intensity reaches a certain minimum value and/or 0, the compensation volume adds additional volume so audio db value isn’t 0.

![image](https://github.com/lightlabpro/LightLabPRO/assets/163465250/1fecdec0-5fa3-4038-80ae-58b0bf569aa5)
