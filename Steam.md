## My steam UI is tiny!!! What do I do?
I edited my `steam.desktop` file (it's in `.local/share/applications`) to have the follow line:
`Exec=env GDK_SCALE=2 /usr/games/steam %U`