[Git](https://git-scm.com/docs/everyday) is hard. [Git workflows](https://gitlab.com/gitlab-org/gitlab/-/issues/14595) are complex. Write code, not git commands. Test and deploy in a flash. Learn later.

<img float=right width=300 src="https://static.tildacdn.com/tild3835-3666-4634-b036-386464303665/photo_2022-09-07_11-.jpg?v20241001" />

`mr` is a CLI tool designed to automate routine git branch flow, such as deploying a feature branch across a complex multi-branch workflow.

`MR` stands for [Merge Request](https://docs.gitlab.com/ee/user/project/merge_requests) (GitLab) or [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests) (GitHub). Here MR stands for branch (ex.: a branch with name `TASK-42`).

`mr` was written to be as git hosting agnostic as possible. If you're ok with some setup, use [glab cli](https://docs.gitlab.com/ee/editor_extensions/gitlab_cli) or [gh cli](https://cli.github.com) instead.

# Installation
* [`node -v`](https://nodejs.org/en/download/package-manager/current) >= `18.12`
* [`git --version`](https://git-scm.com/downloads) >= `2.23`
  * `git --version >= 2.11.0` fallback added since `mr-git-cli 0.1.0`

```
npm install -g mr-git-cli@latest
```
Try it without installing:
```
npx mr-git-cli TASK-42
```

# Usage
## Switch or create topic branch
```sh
# create branch (press Enter to accept)
$ mr TASK-42
# the default repo branch will be detected 
Create new branch 'TASK-4444' from 'origin/main' [Y/n]?
 > git fetch
 > git switch --guess --merge --create TASK-4444 origin/main
Switched to a new branch 'TASK-4444'

# add 'from' to specify any parent branch
$ mr r43 from origin/release

# switch branch
$ mr release
 > git switch --merge --guess release
$ mr TASK-42 
 > git switch --merge --guess TASK-42
```
## Push and create merge request
If you are using GitLab, you can create a GitLab merge request from the command line using [push options](https://docs.gitlab.com/ee/topics/git/commit.html#push-options-for-merge-requests)
```sh
$ mr
> npm test
> git push --set-upstream origin TASK-42:TASK-42 -o merge_request.create
  -o merge_request.title='TASK-42 this is first commit message of branch' -o merge_request.target=main
remote: View merge request for TASK-42:
remote:   https://gitlab.local/jonny64/mr-git-cli/-/merge_requests/1
remote:
To ssh://gitlab.local/jonny64/mr-git-cli.git
 * [new branch]      TASK-42 -> TASK-42
```
GitLab presence is detected by the 'git remote' URL and push options are added to `git push` to create a merge request:
* the first commit message of `git log --reverse --pretty=format:%s master..TASK-42` is added as the MR title
* leading digits of such title are converted to the format TASK-42 to create an [external issue tracker link](https://docs.gitlab.com/ee/user/project/integrations/custom_issue_tracker.html#reference-issues-in-a-custom-issue-tracker) in the merge request title
* merge request target is set as `git config branch.TASK-42.mr-target` (was set when `mr` created the branch)
* `git config branch.TASK-42.description` is set to prevent duplicates:
  * next time you use `mr`, it checks `git config branch.TASK-42.description` and if it is non-empty, it does nothing to prevent duplicate merge requests.

If the branch is already pushed, GitLab push options do nothing. If there is no merge request, you can create it:
* either via the UI
* or delete the branch and re-create it with `mr`: `git push origin --delete TASK-42 && mr`.

You can run merge (see below) at once: it will push as the first step

### Set up test command
Typical workflow:
* a developer commits broken tests
* CI sends you an email about a broken pipeline
* you should fix it. NOW.

`mr` applies the [shift-left](https://en.wikipedia.org/wiki/Shift-left_testing) principle:
* a developer commits broken tests
* the developer can't push: `mr` runs tests BEFORE branch push
* the developer has time to fix it 

`mr` will run this command BEFORE any branch push (topic or integration):
```sh
$ git config mr.test 'npm test'   # for code repo
$ git config mr.test 'yamllint .' # for ci repo
```
You can clear any config value via `git config --unset`

## Merge task to integration branch
```sh
$ mr TASK-42 to release
> git push --set-upstream origin TASK-42:TASK-42
> git switch release
> git merge origin/TASK-42
> npm test
> git push --set-upstream 

# merge current git branch to release
$ mr to release
```

### Set up branch cascade merge
Typical workflow:
* merge to one integration branch (e.g., `test`)
* merge to another integration branch (e.g., `premain`)
* merge to `main`
* everything that goes to `main` should already be merged to the preceding branches in this exact order.

To configure those dependencies:
```sh
$ git config --global branch.main.mr-merge-after test,premain
```
This will confirm merge to test first, then premain, then main (target branch) last (order matters).

Use either `--global` or `--local` setting per repository clone, see `git config` [reference](https://git-scm.com/docs/git-config#FILES).

`mr`:
* checks if the branch was already merged via `git log --oneline origin/master..origin/srcBranch`
* produces merge commands for all dependent branches
```sh
$ mr hotfix to master
 > git push --set-upstream origin hotfix:hotfix
Everything up-to-date

Ok, here is the plan:
  git switch test
  git merge origin/hotfix
  npm test
  git push --set-upstream 
  git switch master
  git merge origin/hotfix
  npm test
  git push --set-upstream 
  git checkout hotfix

Proceed [Y/n]?

> git switch test
> git merge origin/hotfix
> npm test
> git push --set-upstream 
> git switch master
> git merge origin/hotfix
> npm test
> git push --set-upstream 
```

## Aliasing
```sh
$ echo "alias task=mr" >>  ~/.bash_aliases
$ echo "alias deploy=mr" >>  ~/.bash_aliases
$ source ~/.bash_aliases

$ task TASK-42 from production
Create new branch 'TASK-42' from origin/production ? y
> git switch --create --guess TASK-42
# yuck yuck
# git commit
$ deploy
remote: View merge request for TASK-42:
remote:   https://gitlab.local/jonny64/mr-git-cli/-/merge_requests/1
$ deploy TASK-42 to production
> git push --set-upstream origin TASK-42:TASK-42
> git switch production
> git merge origin/TASK-42
> npm test
> git push --set-upstream 
```