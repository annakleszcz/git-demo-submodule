# git-demo-submodule

Shared scripts for the Git submodules demo in https://github.com/akleszcz/web-dev-fun.

These tiny scripts represent tools a team might share between repositories:

- `scripts/update-dependencies.cjs` stands in for a Node.js script that updates dependencies.
- `scripts/validate-changelog.sh` stands in for a changelog check that could run from a Husky pre-commit hook.

The scripts only print a message; their purpose here is to keep the example focused on sharing files through a Git submodule.

## Try the scripts

From a project that has this repository added as a submodule, run:

```sh
node path/to/git-demo-submodule/scripts/update-dependencies.cjs
bash path/to/git-demo-submodule/scripts/validate-changelog.sh
```

For example, a project's `.husky/pre-commit` hook could contain:

```sh
bash path/to/git-demo-submodule/scripts/validate-changelog.sh
```
