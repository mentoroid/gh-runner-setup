# Working on gh-runner-setup

## Working rules (30 December 2026)

Read [current state](STATEOFCODE.md) first.

### Sources of truth

- The scripts. `README.md` explains them.

### New work

- Keep scripts generic and document new settings in `README.md`.

### Verify a change

- `bash -n` on each script and ShellCheck. Test changes on a disposable machine, then confirm the services and runners.

### Never

- Commit secrets, personal data or machine paths.
