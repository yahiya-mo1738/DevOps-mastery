# Dotfiles, Aliases and Troubleshooting

## What are dotfiles?
Configuration files that customise how tools and shells behave. Their names usually begin with a dot.

## What is a shell?
A program that interprets and executes my terminal commands. My Mac uses Zsh.

## What is an alias?
A shortcut for a longer command.

Examples:
- `gs` = `git status`
- `kgp` = `kubectl get pods`
- `dps` = `docker ps`

## Commands learned

| Command | Purpose |
|---|---|
| `echo $SHELL` | Shows my default shell |
| `source ~/.zshrc` | Reloads my Zsh configuration |
| `exec zsh` | Restarts my shell |
| `cat` | Displays file contents |
| `grep` | Searches for text |
| `cp` | Copies files |
| `sed` | Edits text |
| `type` | Identifies how a command is defined |
| `unalias` | Removes an alias |
| `unfunction` | Removes a shell function |
| `aliases` | Displays CoderCo shortcuts |

## Problems encountered

- Missing `.zshrc` configuration file.
- Bash and Zsh compatibility errors.
- Conflicting aliases and functions.
- Git commands being overridden.
- Tab completion not initialised.
- Verification commands incompatible with installed software versions.

## Troubleshooting lessons

- Read error messages carefully.
- Identify the cause before reinstalling software.
- Back up configuration files before editing them.
- Test commands individually.
- Verify that fixes still work after restarting the shell.
- A failing verification script does not necessarily mean the software is broken.

## Final result

- 12 required tools installed.
- 0 missing tools.
- 0 verification warnings.
- Docker running.
- CoderCo aliases installed.
- DevOps environment ready.