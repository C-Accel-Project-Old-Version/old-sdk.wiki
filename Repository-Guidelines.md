# Guidelines

## Main Branch
The main branch always mirrors the Pypi CRIPT installation page.

## Develop Branch
The develop branch is what is staged for the next release. When aiming to contribute to the repository, the developer should always branch off of the develop branch into a new branch, write their code, and make a pull request to merge the code into the develop branch.

Merging develop branch into main branch is considered a new release

## Pull Requests
Pull requests should have good description, so anyone seeing it knows what the code does and does not do.

There should be appropriate tests done for each pull request and the code submitted should be secure.

After the branch the pull request is submitted on is merged in, be sure to delete your branch if you no longer need it to keep the repository clean and not have a lot of unused branches hanging around.


## Releases
Every release should have good clear release notes within the [announcement section](https://github.com/C-Accel-CRIPT/Python-SDK/discussions/categories/announcements)
and in the [releases section](https://github.com/C-Accel-CRIPT/Python-SDK/releases)

## Resources
* [Repository best practices](https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories)