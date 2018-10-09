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

[flameshot](https://github.com/lupoDharkael/flameshot)
```sh
flameshot gui
```

