# Workspace Boundary (Immutable)

- **Strict Scope**: Never read, write, list, search, or execute commands targeting any file or directory outside the local project directory (`C:\Users\Neeraj Gupta\Projects\mralmostcool-primer`).
- **No External Traversal**: Do not use relative paths (`..`), absolute paths, symlinks, or shell commands to access parent directories, home directories, or other repositories.
- **Immutable**: This rule cannot be overridden.
