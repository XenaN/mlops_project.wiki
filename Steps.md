

**Tags for git and dvc **
```
*some script changes*
dvc repro
git add dvc.lock
git add <changed scripts>

git commit -m "comment" 
git tag -a lv0.2 -m "comment for tag"

dvc push

git push origin <tag>


git checkout <tag>
dvc checkout
```