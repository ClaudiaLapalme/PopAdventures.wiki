# Citrix
**You have not chosen to trust "GlobalSign Root CA", the issuer of the server's security certificate**

Make Firefox's certificates accessible to Citrix:

`sudo ln -s /usr/share/ca-certificates/mozilla/* /opt/Citrix/ICAClient/keystore/cacerts`

**Mouse/Keyboard is janky**

1. Go to `~/.ICAClient/wfclient.ini`
2. Change `KeyboardLayout = (User Profile)` to `KeyboardLayout = US`
3. Change `MouseSendsControlV` to `False`