# Description

This repo is essentially an unofficial fork of the original [rose-develop][rose-original].
We'd like to stay in-sync with the original repo, since they're adding features all the time.

   [rose-original]: https://github.com/rose-compiler/rose-develop

The reason we are not building off a major version release is because the team behind the original repo does not seem to believe in having a stable release cycle, and the last official versioned released was over a year ago.
However, development goes on, and we need their updates.

# How to pull and merge from the upstream repo

```
# Add new remote to the repository.
git remote add upstream https://github.com/rose-compiler/rose-develop/
# Fetch changes from remotes.
git fetch origin -v
git fetch upstream -v
# Merge from upstream into master.
git merge upstream/master
```

If you want to automate the process of fetching and merging, you can add a few lines to your `.gitconfig`:

```
[alias]
  pull-from-upstream = !"git fetch origin -v; git fetch upstream -v; git merge upstream/master"
```

You can then pull down the latest changes from upstream with the command: `git pull-from-upstream`
