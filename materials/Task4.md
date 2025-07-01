# Merge Conflict Resolve Simulation

**Workflow:**

```mermaid
flowchart TD
    A[Initialize Git Repository] --> B[Create & switch to feature-1]
    B --> C[Edit and commit home.html]
    C --> D[Switch to feature-2]
    D --> E[Edit and commit home.html in feature-2]
    E --> F[Switch back to feature-1]
    F --> G[Merge feature-2 into feature-1]
    G --> H{Merge Conflict?}
    H -- Yes --> I[Edit home.html to resolve conflict]
    I --> J[Stage and commit resolved file]
    J --> K[Verify merge commit in history]
```

---

1. Initialized Git repository and switched to a new beanch `feature-1`.

2. Created and Committed Changes in feature-1

- Switched to a new branch: `git checkout -b feature-1`

![alt text](image-39.png)

- Created and edited `home.html`.

![alt text](image-29.png)

- Added the file to staged files and committed it.

![alt text](image-40.png)

3. Created and committed changes in feature-2.

- Switched back to the initial branch and created a new branch: `git checkout -b feature-2`

![alt text](image-41.png)

- Edited `home.html`.

![alt text](image-30.png)

- Added the file to staged files and commited it.

![alt text](image-42.png)

4. Attemoted to merge `feature-2` into `feature-1`.

- Switched back to `feature-1` and attempted to merge `feature-2` into `feature-1`.
  A merge conflict occurred because both branches modified the same lines in home.html

![alt text](image-43.png)

- Conflicted `home.html` after trying to merge:

![alt text](image-36.png)

5. Resolve the merge conflict.

- Edited `home.html` to combine the changes that were causing merge conflict or completely create a new change.

![alt text](image-37.png)

- Added the resolved file to staged files and commited it.

6. The resolution was verified.

- Checked the commit history and shows the merge commit integrating `feature-1` and `feature-2`.

![alt text](image-38.png)

---

The merge conflict arose because both feature-1 and feature-2 modified the same lines in home.html.It was resolved manually by editing the file to combine changes and then the resolution is commited.

---
