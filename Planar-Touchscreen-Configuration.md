### Problems
* Touch events are relative to the monitor's dimensions, not the windows'. Not a problem if the window is fullscreen, but still not ideal.

### Kivy Config

Lets kivy see touch events from the display.

Add line under [input] section in ~/.kivy/config.ini. 

`weida = mtdev,/dev/input/event1`

If that does not work your monitor may be on a different event stream. List the connected devices using

`cat /proc/bus/input/devices`

and replace /dev/input/event1 with the relevent event.


### Display config

Fixes touch event inconsistency.

Add the following to /boot/cmdline.txt and restart. Append to first line, do not make a new line.

`usbhid.mousepoll=0`