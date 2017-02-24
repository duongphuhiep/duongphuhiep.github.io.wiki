# Replace the default console with [ConEnum](https://conemu.github.io/)

The following [configuration of ConEnum](https://gist.github.com/duongphuhiep/ee7b82bc7064db49f4947374598af031) setup `alias` (or `doskey`) for 
* Tortoise Git (`tt`)
* Notepad++ (`np`)
* Visual Studio (`vs`)

# `PATH` environement

* Add the following location to the `Path` System environment variable:
  * `C:\Program Files\Git\bin`
  * `C:\Program Files\Git\usr\bin`

so that you can use some linux shell commands `ls`, `rm`, `mkdir`..

* Add to the User environment variable:
 * `H = %USERPROFILE%`

so that you can denote your Home folder with `%H%` (just as the `~` in Linux)

# Multi-clipboard

A developer often need to
- copy several things with `Ctrl+C`
- then `Ctrl+Shift+V` to choose what will be pasted

There is several solution, I use: http://bluemars.org/clipx/
