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
$ mr TASK-42
> git switch --create TASK-42
Switched to a new branch 'TASK-42'
git switch --create TASK-42: 48.636ms
```
## Push and create merge request
```
$ mr
> git symbolic-ref --short HEAD
TASK-42
git symbolic-ref --short HEAD: 37.212ms
> git push origin TASK-42:TASK-42 -o merge_request.create -o merge_request.title='TASK-42' -o merge_request.target=main

```