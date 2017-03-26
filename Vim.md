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
