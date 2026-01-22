# Grip

Grip is a lightweight version control system that implements a small but functional subset of Git-like behaviour. It is designed to provide a clear, concrete understanding of core version control semantics such as indexing, committing, branching, and merging.

Grip stores all repository data inside a local `.grip` directory and operates on ordinary files in the current working directory.

Private Repository - Contact me for access

## Commands

### `grip-init`
Initialises an empty Grip repository.

- Creates a `.grip` directory
- Errors if `.grip` already exists or cannot be created

---

### `grip-add <filenames...>`
Adds one or more files to the index (staging area).

- Only ordinary files in the current directory can be added
- Filenames are simple (no paths)

---

### `grip-commit [-a] -m <message>`
Creates a new commit from the current index.

- Commits are numbered sequentially (0, 1, 2, ...)
- `-a` updates the index for files already tracked in the index using the current directory versions before committing

---

### `grip-log`
Shows commit history.

- Prints one line per commit: `<commit-number> <message>`

---

### `grip-show [commit]:filename`
Displays the contents of a file at a given commit.

- If `commit` is omitted (e.g. `:file`), shows the indexed version

Examples:
- `grip-show 0:a`
- `grip-show :a`

---

### `grip-rm [--force] [--cached] <filenames...>`
Removes files from the index and/or working directory.

- Default: removes from both index and working directory
- `--cached`: removes from index only
- Protects against accidental data loss unless `--force` is supplied

---

### `grip-status`
Shows file status across:
- working directory
- index
- repository (last commit)

Handles common cases such as:
- modified and staged
- modified but not staged
- added to index
- deleted from working directory
- deleted from index
- untracked files

---

### `grip-branch [-d] [branch-name]`
Manages branches.

- No args: lists branches
- With `branch-name`: creates a new branch
- With `-d branch-name`: deletes a branch

---

### `grip-checkout <branch-name>`
Switches to another branch.

- Updates the working directory to match the branch state

---

### `grip-merge (branch-name|commit-number) -m <message>`
Merges changes from another branch or commit into the current branch.

- If a fast-forward is possible, no new commit is created
- If the same file was changed in both branches, merge fails with an error (Grip does not attempt line-based merges)

---

## Behaviour Notes

- All repository data is stored inside `.grip`
- Operates only in the current directory (no subdirectories tracked)
- Uses file contents (not timestamps) to detect changes
- Error messages are written to stderr and non-zero exit codes are used on failures

---

## Implementation Notes

- Implemented in Python
- The repository format inside `.grip` is an implementation detail and may differ from Git
- Command behaviour is designed to closely match standard expectations for an index/commit based VCS
