### Problems
* Touch events are relative to the monitor's dimensions, not the windows'. Not a problem if the window is fullscreen, but still not ideal.

### Kivy Config

Lets kivy see touch events from the display.

Add line under [input] section in ~/.kivy/config.ini. Might have to change event1.

`weida = mtdev,/dev/input/event1`

### Display config

Fixes touch event inconsistency.

Add the following to /boot/cmdline.txt and restart. Append to first line, do not make a new line.

`usbhid.mousepoll=0`