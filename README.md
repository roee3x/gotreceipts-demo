# gotreceipts-demo

**Under construction.** This repository is being set up for version 1.0 of [GotReceipts](https://github.com/roee3x/gotreceipts). Until then, the pull requests here are trials.

A small Python project behind a merge gate. It shows the gate at work in a repository that is not the tool's own.

## What is here

| Part | Where |
|---|---|
| The project: one function, `greeting(name)`, and three tests | `src/greeting/`, `tests/` |
| The policy of the gate | `gotreceipts.json` |
| The door on GitHub's side | `.github/workflows/door.yml` |

## The door

A commit may enter `main` only when it has a record: proof that the checks of the policy ran on exactly that commit, and passed. A commit that changes a protected file also needs the signature of the owner.

The check `Door (record and approval)` asks that question for every pull request, on GitHub's side. GitHub takes the file of that check from `main` and never from the pull request, so a pull request cannot change the door that judges it.

## Run the project

It needs Python 3.11 or newer. In a virtual environment:

```
python -m pip install --upgrade pip
python -m pip install --requirement requirements-dev.txt
python -m pytest
```

## License

MIT. See [LICENSE](LICENSE).
