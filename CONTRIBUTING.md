# Contributing

Thanks for taking a look. This repo is a solo project, and this file records how work is done here.

## Workflow
- Planned work lives in the GitHub issues, grouped by milestone. Pick an issue or open one first.
- Work on a branch named after the issue (for example `fix-12-short-name`) and open a pull request into `main`.
- One change per pull request. Say what changed and how you checked it.
- `main` should stay green. GitHub Actions (`CI`) runs on every push and pull request.

## Run the checks locally
```
dart pub get
dart analyze
dart test
```
Run these before you open a pull request. The same steps run in CI.

## Commits
Short, plain messages that say what changed, for example `Fix return type in insights service`.

## Reporting a problem
Open an issue with what you did, what you expected and what happened. Include the version or commit.
