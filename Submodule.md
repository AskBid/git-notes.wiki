### [Submodule](https://www.youtube.com/watch?v=ZYq3NJnO08U)

```terminal
$ mkdir main
$ cd main
$ git init
$ vim README.md
$ git add .
$ git commit -m 'first commit in main module'
$ git log --online

$ rails new backend --api
$ cd backend
$ git add .
$ git commit -m 'first commit'

$ cd ..
$ git submodule add ./backend
$ git status
$ git add .
$ git commit -m 'add submodule'
$ git log --oneline
```
you can now create the repositories on GitHub then add respective origins to the two repos.
Keep in mind that the repos are separated, so if you commit to sub it won't be a commit in main, and if you commit main while sub is at commit b, then commit sub to c, main will still have a commit pointing at sub b, not c, to make it point to c now you have to commit main again.

to add the GitHub once the repo is created:
```
$ git remote add origin git@github.com:AskBid/main.git
$ git push origin master

$ cd backend
$ git remote add origin git@github.com:AskBid/backend.git
$ git push origin master
```
