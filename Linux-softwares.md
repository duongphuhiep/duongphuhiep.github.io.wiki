# Video Player [mpv](https://mpv.io/)

## Key bindings

[Default shortkey](https://raw.githubusercontent.com/mpv-player/mpv/master/etc/input.conf)

Custom shortkey:

[`~/.config/mpv/input.conf`](https://gist.github.com/duongphuhiep/0aaad4def08520adb0d4542880d1b0b7)


# Video editing

https://kdenlive.org/download/

source: https://opensource.com/life/16/7/22-open-source-tools-creatives?sc_cid=7016000000127eZAAQ

# Record screen to `.gif`
```sh
apt-get install byzanz
```
record 15s screen to a `.gif`
```sh
byzanz-record -c -x 335 -y 273 -w 1508 -h 727 -d 15 --delay=5 demo.gif 
```
* `-c`: cursor
* `-d`: duration

# Screen capture

[ksnip](https://github.com/ksnip/ksnip)

```sh
flatpak run org.ksnip.ksnip -s
```
or
```sh
/usr/bin/flatpak run --branch=stable --arch=x86_64 --command=ksnip org.ksnip.ksnip -s
```

* `-s` means capture an area
* `-d 1` means delay 1 sec

# [Terminator - Linux Terminal](https://github.com/gnome-terminator/terminator/blob/master/INSTALL.md)

https://www.tecmint.com/terminator-a-linux-terminal-emulator-to-manage-multiple-terminal-windows/

* Split Horizontally – Ctrl+Shift+O
* Split Vertically – Ctrl+Shift+E
* Move panel splitter: Ctrl+Shift + Arrow_key
* Search for a Keyword – Ctrl+Shift+f
* Move to other Terminal – Alt+ArrowKey or Ctrl+Shift+N or Ctrl+Tab
* Close the Current Terminal (exit) – Ctrl+Shift+w
* Reset Terminal and Clear Window – Ctrl+Shift+G

other familiar shortcuts:
* Copy a text to clipboard – Ctrl+Shift+c
* Paste a text from Clipboard – Ctrl+Shift+v
* Close the Current Terminal – Ctrl+Shift+w
* Quit the Terminator – Ctrl+Shift+q
* Toggle Between Terminals – Ctrl+Shift+x
* Open New Tab – Ctrl+Shift+t
* Move to Next Tab – Ctrl+page_Down
* Move to Previous Tab – Ctrl+Page_up
* Increase Font size – Ctrl+(+)
* Decrease Font Size – Ctrl+(­)
* Reset Font Size to Original – Ctrl+0
* Toggle Full-Screen Mode – F11
* Reset Terminal – Ctrl+Shift+R
* Remove all the terminal grouping – Super+Shift+t
* Group all Terminal into one – Super+g
