# Manually Deploy to [Pypi](https://pypi.org/)
## Create GitHub Release
> Merging [develop](https://github.com/C-Accel-CRIPT/Python-SDK/tree/develop) branch to [main](https://github.com/C-Accel-CRIPT/Python-SDK) branch is considered a release
1. Clone repo
    1. git clone` CRIPT SDK Repository
1. Bump the ‘version’ of the SDK within setup.cfg appropriately and in compliance to [Semantic Versioning](https://semver.org/) 
1. Merge `develop` branch into `main` branch on GitHub
    * The `main` branch should always reflect what is deployed to [CRIPT Pypi](https://pypi.org/project/cript/)
    * > Warning: Be sure to always do a regular `merge` on GitHub instead of a `Squash & Merge` because `Squash & Merge` will create merge conflicts the next time we need to merge `develop` into `main`
1. Create a new release with a new tag on and deploy it to [GitHub releases](https://github.com/C-Accel-CRIPT/cript/releases)
1. All releases should have clear release notes written and for the user and what concerns them
    * Any breaking changes should be clearly written and a step by step guide to migrating should be provided
        * The user should never be left in confusion as to what the new release means, the changes, and how to upgrade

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