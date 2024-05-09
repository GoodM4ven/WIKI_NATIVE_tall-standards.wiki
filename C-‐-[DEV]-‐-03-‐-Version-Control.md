We strongly recommend using [Graphite](https://graphite.dev) workflow. Just install it globally as a front-end package using [bun](https://bun.sh) or [npm](https://npm.org). And then check out its workflow explained by using its `gt guide workflow`command.

# Workflow

## Initialization

- Open the project using your IDE and its terminal.
- If you haven't initialized git yet (doesn't have a .git folder), then use `gt init` to begin the flow.
- Submit using `gt submit` command.


## Pull-Requesting (Possible Stacking)

1. Checkout where you'd want to be basing your code from.
2. If you have multiple parent main branches (trunks), use `gt config` then `Repository-level settings`, then `Trunk branch` and choose the one you want to be submitting to in the end.
3. Make some changes and then `gt create --all --message "[v1.2.3] Some fix's description"`, which will create a dedicated branch for the changes.
4. If there are modifications and you want to just modify the current branch (feature/fix), then just use `gt modify --all` command.
5. If you want to continue stacking separate changes (features/fixes), keep using `gt create` command just like previously and it will stack them up! You can always check the current situation using `gt log` command.
6. In case you wanted to modify something in a previous code stage (branch), use `gt checkout` then use the arrows to select the branch. You make the modification, then use the same `gt modify --all` command. This will keep your other stuff intact, which is pure **AWESOMENESS!**
7. Once you're done and ready to submit everything in a PR, you can use `gt submit` and add `--stack` in case there will multiple features (branches) at once.
8. And you can still come back to do `gt checkout` then `gt modify --all` and resubmit using `gt submit --stack` at any time; keeping your reviewers satisfied!
9. Once all done and merged through the UI, you can come back and checkout your `main` branch, or whatever you're trunking to, and then do `gt sync` command to do all the leftover cleaning magic.


## Trunking (Choosing Base Branch)

1. Ensure that `main` branch is stable and `gt sync`ed.
2. Let's pretend that we want to create a `dev` branch that is going to be persistent too. So make the changes and `gt create` a branch.
3. Rename the branch to `dev` using `gt rename dev` command.
4. Submit the changes normally.
5. Once merged (into main), switch to main again using `gt checkout main`.
6. Do change the trunk using `gt config` then `Repository-level settings`, then `Trunk branch` and choose the `dev` branch.
7. While you're still checked out in `main` branch, do `gt sync` anew. This time it will ensure that `dev` branch is up-to-date with `main` branch. And ignore deleting `dev` branch.
8. And finally you can checkout to `dev` and continue developing...


## Up-To-Date Sub-Trunks

1. Merge PRs into the `main` branch.
2. Ensure you're on `dev` back again using `gt checkout dev` command. 
3. Synchronize using `gt sync` to remove the PR branches locally and more...
4. Fetch the latest changes using the normal `git fetch origin` command.
5. Rebase the dev branch based on the main trunk's also using ordinary `git rebase origin/main` command.
6. Push the "behind" differences back to dev branch using the usual `git push origin dev` command.

>[!IMPORTANT]
>If this doesn't work, it's because of how awesome forgetting to PR the stuff to main first is! And all thanks to Allah this will gracefully prevent literal disasters. :)

### Create Github Release Tag

1. Change the trunk using `gt config` then `Repository-level settings`, then `Trunk branch` and choose the `main` branch.
2. Switch to it too using `gt checkout main` command.
3. Synchronize using `gt sync` but refuse to remove the `dev` branch obviously...
4. Create the git tag.
5. Push while "following tags", as it's important.
6. Create the release on Github.
7. Now checkout back to `dev` and change the trunk to it too and then sync and choose to "override current" or something like that!