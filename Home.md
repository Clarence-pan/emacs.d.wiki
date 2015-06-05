# How To Use
0. [install emacs](https://github.com/Clarence-pan/emacs.d/wiki/How-To-Install-Emacs).
1. download emacs plugins repo for faster initialization: 
`git checkout projs`
2. init:
` emacs -nw --batch --debug-init -l ~/.emacs.d/init.el -f package-refresh-contents`
 -- there may be errors to fix.