Signed APK of Melina (MIT, upstream MichaelxBelmonte/melina-audio). The app code is unchanged from upstream.

**Install with Obtainium:** add `https://github.com/coilyco/melina-audio`, leave the pre-release option off.

**Known limits**

* The filter cleans only the copy played into the headphones. Sound that leaks past earplugs is untouched.
* Bluetooth audio typically adds about 0.1 to 0.25 s of delay on top of the filter.
* Short sounds over speech are reduced, not removed. In offline tests a cough over speech was cut by about 10 dB, against about 32 dB in a pause.
* Use the phone's built-in mic. A Bluetooth headset mic forces 8 kHz call audio and turns the neural models off.
