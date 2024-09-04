# Goal
This is a common Git flow command wrapper designed to automate routine git branch flow, such as deploying a feature branch as a GitLab merge request across a complex multi-branch workflow.

`MR` stands for [Merge Request](https://docs.gitlab.com/ee/user/project/merge_requests) (GitLab), Change Request (Perforce), or [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests) (GitHub).

In this document MR stands for both feature branch (ex.: a branch with name `TASK-42`) and associated merge request.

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
> git push origin TASK-42:TASK-42 -o merge_request.create
  -o merge_request.title='TASK-42' -o merge_request.target=main
remote: View merge request for TASK-42:
remote:   https://gitlab.company.local/jonny64/deploy-mr/-/merge_requests/1
remote:
To ssh://gitlab.company.local/jonny64/deploy-mr.git
 * [new branch]      TASK-42 -> TASK-42
```

## Merge task to integration branch
```
$ mr TASK-42 test
# TBD
```
