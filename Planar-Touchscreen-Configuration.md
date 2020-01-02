### Kivy Config
Add line under [input] section in ~/.kivy/config.ini. Might have to change event1.

`weida = mtdev,/dev/input/event1`

### Display config
Add line to /boot/cmdline.txt and restart.

`usbhid.mousepoll=0`