Signed APK of Melina (MIT, upstream MichaelxBelmonte/melina-audio) with one added preset, **TRIGGER FILTER**, selected at launch: DeepFilterNet3, raw capture, Silero VAD, natural fitting, 0 dB gain, full denoise, no quiet-speech boost, system noise suppression and AGC off. It updates in place over the previous release.

**Install with Obtainium:** add `https://github.com/coilyco/melina-audio`, leave the pre-release option off.

**Letting a sound through:** the VOICE FOCUS / BYPASS button plays the microphone unfiltered, for alarms, doorbells and car horns. Pressing it switches the preset label to CUSTOM, and tapping TRIGGER FILTER again (while stopped) restores it.

**Known limits**

* The filter cleans only the copy played into the headphones. Sound that leaks past earplugs is untouched.
* Bluetooth audio typically adds about 0.1 to 0.25 s of delay on top of the filter.
* Short sounds over speech are reduced, not removed. In offline tests a cough over speech was cut by about 10 dB, against about 32 dB in a pause.
* Use the phone's built-in mic. A Bluetooth headset mic forces 8 kHz call audio and turns the neural models off.
* The load figure should stay under 100 percent. It has not been measured on a Pixel yet.
