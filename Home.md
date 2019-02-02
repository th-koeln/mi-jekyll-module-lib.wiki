## Git Subtree Links
- https://artemis.atlassian.net/wiki/spaces/PD/pages/41648134/git+subtrees
- https://www.youtube.com/watch?v=t3Qhon7burE

## Git Subtree Commands

### Add Remote for subtree
git remote add -f mi-jekyll-module-lib git@github.com:th-koeln/mi-jekyll-module-lib.git

### Add Subtree itself
git subtree add --prefix=mi-lib/ mi-jekyll-module-lib master

### Pull Changes from Subtree Master
git subtree pull --prefix=mi-lib/ mi-jekyll-module-lib master