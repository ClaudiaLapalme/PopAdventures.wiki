## How do I get the RGB to look the way I want on startup?
1. Download the 64bit .deb file from OpenRGB
2. Add the following service (I currently have it in `/etc/systemd/system`): 
```
[Unit]
Description=OpenRGB control

[Service]
Type=simple
ExecStart=/usr/bin/openrgb --device 0 -b 100 -c FFFFFF -m Static
ExecStop=/usr/bin/openrgb --device 0 -b 100 -c FFFFFF -m Static

[Install]
WantedBy=multi-user.target
```
3. Reload daemon: `sudo systemctl daemon-reload`
4. Enable service: `sudo systemctl enable openrgb`
5. Start service: `sudo systemctl start openrgb`