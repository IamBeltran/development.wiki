# Cheatsheets

## GIT Cheatsheet

### GIT MV

git-mv - Move or rename a file, a directory, or a symlink

`git mv [-v] [-f] [-n] [-k] <source> <destination>`

```bash
# git mv [-v] [-f] [-n] [-k] <source> <destination>

# Se renombra el archivo index.js a version 1.js
git mv index.txt version1.txt

# Se mueve el archivo index.js a src/to/index.js
git mv index.txt src/to/index.js

# Se renombra y mueve de direcion el archivo src/index.js a src/new-directory/version 1.js
git mv src/index.js a src/new-directory/version 1.js
```
