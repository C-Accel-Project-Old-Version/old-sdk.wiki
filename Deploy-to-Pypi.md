# Manually Deploy to [Pypi](https://pypi.org/)


## Create GitHub Release
> Merging [develop](https://github.com/C-Accel-CRIPT/Python-SDK/tree/develop) branch to [main](https://github.com/C-Accel-CRIPT/Python-SDK) branch is considered a release
1. Clone repo
    1. git clone` CRIPT SDK Repository
1. **Bump the ‘version’ of the SDK within setup.cfg appropriately and in compliance to [Semantic Versioning](https://semver.org/)** 
1. Merge `develop` branch into `main` branch on GitHub
    * The `main` branch should always reflect what is deployed to [CRIPT Pypi](https://pypi.org/project/cript/)
    * > Warning: Be sure to always do a regular `merge` on GitHub instead of a `Squash & Merge` because `Squash & Merge` will create merge conflicts the next time we need to merge `develop` into `main`
1. Create a new release with a new tag on and deploy it to [GitHub releases](https://github.com/C-Accel-CRIPT/cript/releases)
1. All releases should have clear release notes written and for the user and what concerns them
    * Any breaking changes should be clearly written and a step by step guide to migrating should be provided
        * The user should never be left in confusion as to what the new release means, the changes, and how to upgrade
1. Make an announcement on the appropriate channels such as [CRIPT Python SDK discussions](https://github.com/C-Accel-CRIPT/Python-SDK/discussions)

---

## Resolving `develop` and `main` Merge Conflict

### Resolve Merge Conflicts Normally
This is the most recommended way or fixing the merge conflicts. Fix merge conflicts either by fixing them in GitHub editor or via 
`git merge <branch name>`.

### Force Push `develop` to `main`
> If there are any better practices please feel free to update this wiki with the best practices. I think this is not the best practice, but this is what we were able to figure out at the time.

Previously in release of v2.0.0 we merged `develop` into `main` via `squash & merge`, which later created a ton of merge conflicts.
The way we fixed these merge conflicts was via force pushing `develop` into `main` and completely overwriting `main` branches history with `develop`. 
Then, deleting our local `main` branch, and fetching it again from the repository.
It is recommended to make an [announcement on the discussions page](https://github.com/C-Accel-CRIPT/Python-SDK/discussions)
so that everyone using the SDK `main` branch, can delete their local copy and pull down the new one.

#### Terminal Commands to Force Push `Develop` Onto `Main`

**Force Push Develop Onto Main**
```bash
git checkout develop
git push origin develop:main --force     # force push develop onto main
```

**Refresh Main From Repo**
```bash
git branch -d main   # delete the local main branch
git fetch origin     # fetch the latest branches from remote
git checkout main    # checkout the new main which is now the same as develop
```

---

## Create a Pypi Release
1. Checkout to main branch
    1. `git checkout main`
1. Install dependencies
    1. `pip install build`
    1. `pip install twine`
1. Build the package
    1. `Python -m build`
1. Deploy with twine
    1. `twine upload dist/*`

---

## Writing Release Notes
> documentation/tutorial coming soon...


---

# Resources
* [GitHub git merge conflict documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line)
* [FreeCodeCamp git merge conflict documentation](https://www.freecodecamp.org/news/how-to-fix-merge-conflicts-in-git/)
* [Atlassian git merge conflicts](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts)
* [Fun YouTube video tutorial on git merge conflicts by TheCodingTrain](https://youtu.be/JtIX3HJKwfo?si=3IuGgmNmsBXuWjde)
* [IntelliJ IDEA git merge conflict resolution YouTube video tutorial](https://youtu.be/mSfq1SoMocg?si=bmlvdPVcF-3avVLq)
* [Git and GitHub FreeCodeCamp YouTube tutorial playlist](https://www.youtube.com/watch?v=RGOj5yH7evk&list=PLLJ1hZKyeCH1I8dP0UNTpWoIhsl6KpVbu)