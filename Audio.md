## Audio keeps reverting back to HDMI
I found the answer [here](https://askubuntu.com/questions/1061414/how-to-disable-pulseaudio-automatic-device-switch). I edited `/etc/pulse/default.pa` to comment out `load-module module-switch-on-port-available`, because it was being called every time my monitors went to sleep (including the weird glitchy thing on launch of video games).

## Microphone volume is always reverting back to super low
Make sure your apps aren't automatically adjusting your volume, you blind pig.

## Headphones keep popping
[Arch Linux Troubleshooting](https://wiki.archlinux.org/title/PulseAudio/Troubleshooting#Audio_quality)

## Spotify UI is tiny (flatpak version)

1. find the `.desktop` file here: `~/.local/share/flatpak/exports/share/applications`
2. `Exec=spotify --force-device-scale-factor=1.5`