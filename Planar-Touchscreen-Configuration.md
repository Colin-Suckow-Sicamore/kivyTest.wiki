### Kivy Config
Add line under [input] section in ~/.kivy/config.ini. Might have to change event1.

`weida = mtdev,/dev/input/event1`

### Display config
Add the following to /boot/cmdline.txt and restart. Append to first line, do not make a new line.

`usbhid.mousepoll=0`