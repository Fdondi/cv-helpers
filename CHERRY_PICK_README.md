# Cherry-Pick All Branches Tool

A cross-platform Python tool to automatically cherry-pick the last commit(s) to all branches in your repository, with conflict detection and resume capability.

## Features

- ✅ Cross-platform (Windows, Linux, macOS)
- ✅ Automatically cherry-picks last commit(s) to all branches
- ✅ Pauses on conflicts and waits for manual resolution
- ✅ Resume capability - can continue where it left off
- ✅ Exclude specific branches from cherry-picking
- ✅ State saving for crash recovery
- ✅ Automatically detects already-applied commits
- ✅ **LaTeX/PDF-friendly conflict handling for `cv.tex`/`cv.pdf`**: tries to regenerate conflicted `cv.pdf` from `cv.tex` first

## Requirements

- Python 3.6 or higher
- Git installed and available in PATH
- (Optional) `latexmk` or `pdflatex` available in PATH if you want automatic LaTeX compilation

## Usage

### Basic Usage

Cherry-pick the last commit to all branches (except current):

```bash
python cherry_pick_all_branches.py
```

### Exclude Branches

Exclude specific branches from cherry-picking:

```bash
python cherry_pick_all_branches.py --exclude-branch main --exclude-branch develop
```

### Resume from Saved State

If the script was interrupted, resume from where it left off:

```bash
python cherry_pick_all_branches.py --resume
```

Or if the state file exists, the script will automatically detect it and ask if you want to resume.

### Custom State File

Specify a custom location for the state file:

```bash
python cherry_pick_all_branches.py --state-file .my-cherry-pick-state.json
```

## How It Works

1. **Preparation**: Gets the hash of the last commit (or last N commits) and lists all local branches
2. **Processing**: For each branch:
   - Switches to the branch
   - Checks if commit is already present (skips if so)
   - Attempts cherry-pick
3. **Conflict Handling (cv-only)**:
   - If conflicts occur, it shows `git status`
   - **If `cv.pdf` is conflicted**, it first attempts to regenerate it from the matching `cv.tex` in the same folder, opens the PDF for review, and stages it (often resolving the binary conflict)
   - If conflicts remain, you resolve them manually and stage the files
   - The script continues with `git cherry-pick --continue`
4. **State Management**:
   - Saves progress to a state file (`.cherry-pick-state.json` by default)
   - Allows resuming after interruption
   - Cleans up state file on completion

## Conflict Resolution Workflow

When a conflict is detected:

1. The script pauses and shows the current git status
2. If `cv.pdf` is conflicted:
   - It compiles the matching `cv.tex` first (using `latexmk` or `pdflatex` as normal system commands, **not** as a git subcommand)
   - It opens `cv.pdf` for review
   - If you confirm it looks correct, it stages `cv.pdf` to resolve the conflict
3. If other conflicts remain:
   - Resolve conflicts manually
   - Stage resolved files: `git add <resolved-files>`
4. Confirm when prompted and the script runs `git cherry-pick --continue`

To abort a cherry-pick:
- Type `abort` when prompted - the script will run `git cherry-pick --abort`

## Troubleshooting

**Q: I see `git: 'pdflatex' is not a git command`**

A: This happens if LaTeX compilation is invoked via `git`. The script runs `latexmk`/`pdflatex` directly via subprocess.

**Q: The script can't regenerate a conflicted `cv.pdf`**

A: Auto-regeneration only works when `cv.tex` is located next to `cv.pdf` with the same basename and `cv.tex` is not itself conflicted.

## License

This tool is provided as-is for your use.

