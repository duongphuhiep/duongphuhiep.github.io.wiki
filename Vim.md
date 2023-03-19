# Selection (`V`) and moving around

## Basic (No need to remember because usual key strokes)

| Go to         | Command                        | Key       |
|---------------|--------------------------------|-----------|
| Begin of File | **gg** or **1G**               | Ctrl+Home |
| End of File   | **G**                          | Ctrl+End  |
| Begin of Line | **^** (no-whitespace) or **0** | Home      |
| End of Line   | **$**                          | End       |

## Fast move

| Go to         | Command                        | Key       |
|---------------|--------------------------------|-----------|
| Word          | **w**, **b**                   |
| Word (until next whitespace) | **W** / **B** | Ctrl+Left/Right
| Block (until nex blank line) | **{** / **}**
| Undo Move (jump to previous) | **``**
| Goto Line | n**G** |

## Delete all

`:%d`

## Line numbers

| Show         | Command                        | Alternative      | comment |
|---------------|--------------------------------|--------------|-----|
| Line Number | **:set invnumber** | `:set number` / `:set nonumber` /
| Relative Number | **:set invrelativenumber** | <div> `:set relativenumber` </div> `:set norelativenumber`| delete 8 lines: `8dd`  |

## Search

| Search         | Command                        |
|---------------|--------------------------------|
| Search Forward | **/**text |
| Search Backward | **?**text |
| Next | **n** |
| Previous | **N** |

## Copy Paste Cut

|         | Command                        | Note       |
|---------------|--------------------------------|-----------|
| Select Text | **v** | (**V**: select line) |
| Copy (yank to buffer) | **y** |
| Paste | **p** |
| Cut | **d** |

## Undo

|         | Command                        | Example       |
|---------------|--------------------------------|-----------|
| Undo | **u** | 3**u**: undo 3 times |
| Redo | **Ctrl+R** |

## File
| Go to         | Command                        |
|---------------|--------------------------------|
| Reload file | **:e!** |

# Make vim use the system clipboard

1. check if vim support for clipboard system
```
vim --version | grep clipboard
```
* If you see `+clipboard or +xterm_clipboard, you are good to go. 
* If it's -clipboard and  -xterm_clipboard, then (Ubuntu) install:
```
sudo apt install vim-gtk
```

2. Put it in `.vimrc`
```
set clipboard=unnamed,unnamedplus
```

Source: http://vim.wikia.com/wiki/Accessing_the_system_clipboard
