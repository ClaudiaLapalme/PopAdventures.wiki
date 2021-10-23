## My audio keeps reverting back to HDMI, what do I do??
I found the answer [here](https://askubuntu.com/questions/1061414/how-to-disable-pulseaudio-automatic-device-switch). I edited `/etc/pulse/default.pa` to comment out `load-module module-switch-on-port-available`, because it was being called every time my monitors went to sleep (including the weird glitchy thing on launch of video games).

## My microphone volume is always reverting back to super low, what do I do??
Make sure your apps aren't automatically adjusting your volume, you blind pig.