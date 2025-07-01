# Git Hooks - `pre-commit`

Git hooks are scripts that run automatically every time a particular event occurs in a Git repository.
[Git Hooks](https://git-scm.com/book/ms/v2/Customizing-Git-Git-Hooks)

![alt text](image-33.png)

---

## Installing a Hook

- The hooks are all stored in the hooks subdirectory of the Git directory `.git/hooks`.

- To enable a hook script, put a file in the hooks subdirectory of .git directory.

---

### Pre-commit

The pre-commit hook is run first, before the commit message is typed. It’s used to inspect the snapshot that’s about to be committed, to see if something is forgotten, to make sure tests run, or to examine something to inspect in the code.
Exiting non-zero from this hook aborts the commit.

---

**Workflow:**

```mermaid
flowchart TD
A[Start Commit] --> B[Git runs pre-commit hook]
B --> C[Check staged files]
C --> D{Is config.js staged?}
D -- Yes --> E[Abort commit]
E --> F[Show error message]
D -- No --> G[Allow commit to proceed]
G --> H[Commit successful]
```

#### Pre-commit hook to prevent committing `config.js`

- Preventing committing sensitive files which contains credentials in config.js.

- Created a pre-commit hook script

- Created a `pre-commit` file in `.git/hooks/pre-commit` and made it executable.

![alt text](image-28.png)

- Script where it checks from the staged file if it contains `config.js` it blocks the commit if it is present otherwise the commit is proceeded.

![alt text](image-25.png)

- Tried to add `config.js` in the commit. The commit is blocked and error is given.

![alt text](image-27.png)

Similarly, Git hooks help us automate checks before commits.

---
