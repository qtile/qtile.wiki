# Some quick info on git usage and troubleshooting
<br>

## Undo mistakes
`git reflog` to view history of git actions/states and find last good one.<br>
`git reset HEAD@{#}` to go back to last good git state.

<br><br>
## Download a fork
`git clone https://github.com/your_username/qtile.git`

### Download a single branch (not recommended)
`git clone https://github.com/your_username/qtile.git --branch branchname --single-branch`

### Download other branches after single branch
`git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"` <br>
`git fetch origin`

<br><br>
## Commit and push changes
`git commit -a -m "commit message"` -a is optional <br>
`git push origin branchname`

<br><br>
## Merge commits from upstream
`git fetch origin`<br>
`git pull` (-r to rebase instead of merge?)<br>

<br><br>
## Squash commits
### Method 1
run `git rebase -i master` then change all but first commit from `pick` to `s` or `squash`

### Method 2 (only works if no one else has merged commits after you start)
`git reset --soft HEAD~#` where # is the number of commits you've made.<br>
`git commit -a -m "messages from previous commits"`<br>
`git push --force origin branchname`<br>

<br><br>
## Tips and tricks
- Don't make changes on your master/main branch.
  Create another branch and use main as a reference point.
- `git rev-parse` branchname and origin/branchname to check commit SHAs