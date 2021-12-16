## How do I get the RGB to look the way I want on startup?
1. Download the 64bit .deb file from OpenRGB
2. Add the following service: 
```
[Unit]
Description=OpenRGB control

[Service]
Type=simple
ExecStart=/usr/bin/openrgb -c FFFFFF -m Static
ExecStop=/usr/bin/openrgb -c FFFFFF -m Static
RemainAfterExit=yes

[Install]
WantedBy=default.target
```
3. Reload daemon
4. Enable service