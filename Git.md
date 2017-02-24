# Course Git

https://classroom.udacity.com/courses/ud775

Setup working space

https://classroom.udacity.com/courses/ud775/lessons/2980038599/concepts/33331589510923

# SVN-like revision number 

In SVN the "Revision Number" could tell the order of commit. In GIT, we have `git describe`.
```
git describe [<SHA>]
```
It will count the number of commit from the last annotated tag. Example `v0.0.0-114-gbcb5fb2`
- it is the 114th commit since the tag v0.0.0
- the `bcb5fb2` (`SHA`) is still need, because we might have many 114th commit from other branches

if you don't have any tag, `git describe` will return `fatal: No names found, cannot describe anything.`

You will have to create a tag somewhere, for example 'v0.0.0' for the 'initial commit'
```
git tag -a 'v0.0.0' -m 'genesis' <SHA of the first commit>
```
To find the `<SHA of the first commit>`:
```
git log --oneline --reverse | head
```
## Commit info
when you see a 'v0.0.0-114-g**bcb5fb2**' and asking what is the commit **`bcb5fb2`**
```
git show bcb5fb2
```

# Compare anything
```
git difftool fc7bb30..3def1e1 -- animal/index.html
git diff mybranch..master -- myfile.cs
```
the `<SHA>` might coming from 2 different branches

# Understand HEAD~1 and HEAD^

[Source](http://stackoverflow.com/questions/2221658/whats-the-difference-between-head-and-head-in-git)
* HEAD^1, HEAD^2: select parent 1 or 2
* HEAD~3: select the precedent 3rd commits (ancestor)
* Not just HEAD, it also works with other `<commit-sha>` (eg: `fc7bb30~2^1`)

```
G   H   I   J
 \ /     \ /
  D   E   F
   \  |  / \
    \ | /   |
     \|/    |
      B     C
       \   /
        \ /
         A

A =      = A^0
B = A^   = A^1     = A~1
C = A^2  = A^2
D = A^^  = A^1^1   = A~2
E = B^2  = A^^2
F = B^3  = A^^3
G = A^^^ = A^1^1^1 = A~3
H = D^2  = B^^2    = A^^^2  = A~2^2
I = F^   = B^3^    = A^^3^
J = F^2  = B^3^2   = A^^3^2
```

# Git Alias

Here is my [~/.gitconfig](https://gist.github.com/duongphuhiep/0801616d8c87bb71c535e8fbcd71e263)

## Use default graphic tools
* `git gui` to build commit
* `gitk --all` to see history and all branches 
* `git difftool` to compare

## Mix with [TortoiseGit command line](https://tortoisegit.org/docs/tortoisegit/tgit-automation.html)

[Tips for Windows Users](https://github.com/duongphuhiep/duongphuhiep.github.io/wiki/Windows-tools-for-Developers)

Shorten the command line
```
doskey tt='TortoiseGitProc.exe /command:'$*
```
Show history
```
tt log
tt log /path:Foo\Bar.js
```
Switch branches
```
tt switch
```


