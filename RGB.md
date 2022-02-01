## How do I get the RGB to look the way I want on startup?
1. Download the 64bit .deb file from OpenRGB
2. Add the following service (I currently have it in `/etc/systemd/system`): 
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
3. Reload daemon: `sudo systemctl daemon-reload`
4. Enable service: `sudo systemctl enable openrgb`
5. Start service: `sudo systemctl openrgb start`