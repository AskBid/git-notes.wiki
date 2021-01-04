Unstage a file
```
git reset HEAD -- Rakefile
```

***

Undo Last Git Commit with reset
```
git reset --soft HEAD~1
git reset --hard HEAD~1
git reset --hard 4a155e5
```

***

for checking complete changes between past commits:
```
  git diff <commit_Id_1> <commit_Id_2>
```
For checking only the changed/added/deleted files:
```
  git diff <commit_Id_1> <commit_Id_2> --name-only
```

***
```
    $ git fetch --all --tags

    $ git tag

    git branch
    
    git checkout tags/1.15.1

    cabal update
```