Non invasive:
```bash
# List all branches (remote and local): ublas branches start with ublas_
git branch -a
```

```bash
# Checkout (switch) to a branch
git checkout ublas_sandbox0001_github_playground
```
```bash
# Checkout master
git checkout master
```


```bash
# View changed files in the working directory
git status
```

```bash
# View changes to tracked files:
git diff
```
```bash
# Locally compare changes (trial merge) for example with ublas_develop branch:
git checkout ublas_develop
git checkout -b trial_merge
git merge <BRANCH_NAME>

# Show diff:
git diff ublas_develop

# Delete the trial_merge branch:
git checkout ublas_develop
git branch -D trial_merge
```
Invasive:

```bash
# To pull (download) all submodules in modular-boost: (Make sure you are in the modular-boost directory and not in any submodule):
git submodule foreach git pull
```

```bash
# To pull (download) only ublas
# change directory to .../ublas
git pull
```

```bash
# Add a file to git tracking
git add -p <file>
```

```bash
# Commit changes (mark them for pushing)
git commit -am "This is a test commit"
```

```bash
# Push (Upload) your changes to remote
git push
```