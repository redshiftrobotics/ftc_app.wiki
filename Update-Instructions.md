Every so often, FIRST releases a new version of the FTC SDK. When that happens, here's how to update this repo while maintaining a clean git history. (The process is basically the same for updating the team repos from this one, and I've included a pasteable script.)

---

## Update this repo

```bash
# WARNING: As always with git, proceed with caution and make lots of backups.
# WARNING: During this process, you may need to resolve some merge conflicts.
# IMPORTANT: This script updates master. You should change it if you want to
# 			 update a different branch.

git remote add ftc_app https://github.com/ftctechnh/ftc_app
git fetch ftc_app
git checkout --orphan tmp/update-ftc-sdk ftc_app/master
git commit -am "chore: clone from FTC SDK" -m "$(git log -1 ftc_app/master)"
git checkout -b update-sdk master
git rebase --onto tmp/update-ftc-sdk "$(git rev-list --max-parents=0 HEAD)" update-sdk
git remote rm ftc_app
git branch -D tmp/update-ftc-sdk
git push -u origin update-sdk

# Now you can submit a PR!
```

---

## Update team repos

```bash
# WARNING: As always with git, proceed with caution and make lots of backups.
# WARNING: During this process, you may need to resolve some merge conflicts.
# IMPORTANT: This script updates from master. You should change it if you want
# 			 to update a different one.

git remote add ftc_app https://github.com/redshiftrobotics/ftc_app
git fetch ftc_app
git checkout --orphan tmp/new-ftc-sdk ftc_app/master
git commit -am "chore: update FTC SDK" -m "$(git log "$(git rev-list --max-parents=0 ftc_app/master)")"
git checkout -b tmp/resolve-merge-conflicts "$(git rev-list --max-parents=0 master)"
git merge -Xtheirs --allow-unrelated-histories --squash tmp/new-ftc-sdk
git commit -am "$(git log -1 tmp/new-ftc-sdk)"
git checkout -b update-sdk master
git merge tmp/resolve-merge-conflicts
git remote rm ftc_app
git branch -D tmp/update-ftc-sdk
git branch -D tmp/resolve-merge-conflicts
git push -u origin update-sdk

# Now you can submit a PR!
```

If any of these don't work, contact [@ariporad](https://github.com/ariporad).