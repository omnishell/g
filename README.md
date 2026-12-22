```python
  /000000
 /00__  00
| 00  \ 00
| 00  | 00
|  0000000
 \____  00
 /00  \ 00
|  000000/
 \______/
```

# About

`g` is an interactive Git workflow management tool for the [Omni framework](https://github.com/omnishell/omni). It provides fast staging shortcuts, conventional commits, history editing, branch and tag management, merge conflict resolution, and remote management with `fzf` and `vimdiff`.

# Install

## Dependencies

- `bash`
- `git`
- `fzf`
- Optional: `vimdiff`

## Installation

```bash
omni providers install omni
omni tools use g --provider omni
```

# Basic Usage

```bash
# Stage changes and inspect status
g .
g . -a

# Create a conventional commit
g commit new feat: "add new feature"

# Create a branch and a semantic version tag
g branch new feature/login
g tag new patch

# Push changes
g send
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc g`.
