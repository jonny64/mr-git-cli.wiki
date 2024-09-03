# Goal
This is a common Git flow command wrapper designed to automate routine git branch flow, such as deploying a feature branch as a GitLab merge request across a complex multi-branch workflow.

If you're using gitlab only look for [glab cli](https://docs.gitlab.com/ee/editor_extensions/gitlab_cli) instead.

# Installation
```
npm install -g deploy-mr@latest
```

# Usage
## Switch or create topic branch
```
$ mr TASK-2841
> git switch --create TASK-2841
Switched to a new branch 'TASK-2841'
git switch --create TASK-2841: 48.636ms
```
## Push and create merge request
```
$ mr
# TBD
```