## On `develop`

```sh-session
$ git checkout release
```


## On `release`

```sh-session
$ npx oclif-dev manifest
$ npx oclif-dev readme
$ npx sort-package-json
```


## On `main`

```sh-session
$ git checkout main
$ git rebase -m release
$ git push
```


## On `develop`

```sh-session
$ git checkout develop
$ git rebase -m main
$ git push
```