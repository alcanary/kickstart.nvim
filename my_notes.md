To fetch future updates
```bash
git fetch upstream
git switch master && git merge --ff-only upstream/master && git push
git switch my-config && git merge master
```