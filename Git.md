# Understand HEAD~1 and HEAD^

[Source](http://stackoverflow.com/questions/2221658/whats-the-difference-between-head-and-head-in-git)
* HEAD^1, HEAD^2: select parent 1 or 2
* HEAD~3: select the precedent 3rd commits (ancestor)
* Not just HEAD, it work also work with other <commit-sha>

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

# Compare anything
```
git difftool fc7bb30..3def1e1 -- animal/index.html
git diff mybranch..master -- myfile.cs
```
the <SHA> might coming from 2 different branches