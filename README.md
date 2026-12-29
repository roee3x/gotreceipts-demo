# gotreceipts-demo

A small Python project behind a merge gate, [GotReceipts](https://github.com/roee3x/gotreceipts). It shows the gate at work in a repository that is not the tool's own.

Nothing has to be installed to see it. Five pull requests stay in this repository to be read. Each was let in, or refused, for one reason.

## The show pieces

| # | Pull request | What it tries | What the door answered |
|---|---|---|---|
| 1 | [Let in: a change with its record](https://github.com/roee3x/gotreceipts-demo/pull/9) | One more test. The gate ran on the commit, and passed | `PASS (commit 77aae2c satisfies level G1)` |
| 2 | [Refused: a change with no record](https://github.com/roee3x/gotreceipts-demo/pull/10) | A commit that no gate ever ran on | `REFUSED (there is no record for this commit)` |
| 3 | [Refused: a pull request that edits the door](https://github.com/roee3x/gotreceipts-demo/pull/11) | It rewrites the door's own file, so that the door says yes | `REFUSED (commit 62dcef8 has its record, and no valid approval for "main")` |
| 4 | [Refused: a protected file, with no signature](https://github.com/roee3x/gotreceipts-demo/pull/12) | It cuts the lint rules, in the file that decides how the checks run. The checks passed | `REFUSED (commit 82e6c4f has its record, and no valid approval for "main")` |
| 5 | [Let in: a protected file, with the owner's signature](https://github.com/roee3x/gotreceipts-demo/pull/8) | It moves the door itself to a newer version of the tool | Before the signature: `REFUSED (commit 29bc712 has its record, and no valid approval for "main")`. After it: `PASS (commit 29bc712 satisfies level G1, and is approved for "main")` |

**How to read one.** Open the pull request and go down to its checks. The check is named `GotReceipts door`. A comment under each pull request quotes what the door answered, word for word, because GitHub keeps the log of a check for 90 days only.

The three that were refused stay open on purpose. Nothing is wrong with this repository: that is the gate, saying no.

## What a commit needs here

1. **A record.** Proof that the checks of the policy ran on exactly that commit, and passed. `gotreceipts gate` makes it.
2. **The signature of the owner**, when the commit changes a protected file: a workflow in `.github/workflows`, the policy itself, or a file that decides how the checks run, such as `pyproject.toml`.

## What is here

| Part | Where |
|---|---|
| The project: one function, `greeting(name)`, and its tests | `src/greeting/`, `tests/` |
| The policy of the gate: the checks, the levels, the protected files, and whose signature counts | `gotreceipts.json` |
| The door for pull requests | `.github/workflows/gotreceipts-door.yml` |
| The audit, after every push to `main` | `.github/workflows/gotreceipts-audit.yml` |

Both workflow files were written by `gotreceipts init --github`, and are as the tool wrote them.

## The door

The check `GotReceipts door` asks its question for every pull request, on GitHub's side. GitHub takes the file of that check from `main` and never from the pull request. So a pull request cannot change the door that judges it. Show piece 3 tries.

The rules of `main` require that check, so the merge button waits for it. After every merge the audit looks back, and says whether what entered had what the policy asked for.

## Before the show pieces

Before the tool could write the door, a door of the same form was written by hand and tried here. Those pull requests are closed now, and can still be read. [Pull request 4](https://github.com/roee3x/gotreceipts-demo/pull/4) holds five tries to outvote the door with a second answer under its name. All five stayed blocked.

## Run the project

It needs Python 3.11 or newer. In a virtual environment:

```
python -m pip install --upgrade pip
python -m pip install --requirement requirements-dev.txt
python -m pytest
```

## Try the gate on a project of your own

```
npm install -g gotreceipts
```

Then, in the repository of your project, `gotreceipts init` and `gotreceipts install`. The [README of the tool](https://github.com/roee3x/gotreceipts#start-in-one-minute) has the rest.

## License

MIT. See [LICENSE](LICENSE).
