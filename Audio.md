## Audio keeps reverting back to HDMI
I found the answer [here](https://askubuntu.com/questions/1061414/how-to-disable-pulseaudio-automatic-device-switch). I edited `/etc/pulse/default.pa` to comment out `load-module module-switch-on-port-available`, because it was being called every time my monitors went to sleep (including the weird glitchy thing on launch of video games).

## Microphone volume is always reverting back to super low
Make sure your apps aren't automatically adjusting your volume, you blind pig.

## Headphones keep popping
1. Open terminal
2. copy and paste > `sudo vim /sys/module/snd_hda_intel/parameters/power_save`
3. change value from 1 to 0