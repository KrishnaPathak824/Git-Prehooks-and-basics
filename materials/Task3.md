# Recover deleted git branch from local

[Git reflog](https://imran-ahmad.medium.com/how-to-recover-restore-deleted-git-branch-5a068c07bed2)

`git reflog` gives list of all recent actions in the repository, including the SHA (commit hash). `reflog` only exists on your local machine. Git `reflog` entries are garbage collected after a while.

**Workflow:**

```mermaid
flowchart TD
    A[Create GitHub Repo with dev branch] --> B[Create 'test' branch and commit app.js]
    B --> C[Check git reflog - commit hash recorded]
    C --> D[Delete 'test' branch]
    D --> E[Check reflog again - commit still exists]
    E --> F[Recover branch using commit hash]
    F --> G[Branch and content restored successfully]
```

---

1. Created a github repo with `dev` as default branch.

![alt text](image.png)

2. Checked the Reflog on the `dev` Branch.

![alt text](image-1.png)

3. Created a new branch `test` and commited changes by add an `app.js` file.

- The `reflog` shows the recent actions and their SHA (commit hash).
  A new `HEAD@{0}` was created while commiting to the new branch as the latest action.

![alt text](image-2.png)

3. Deleted the `test` branch.

- The `reflog` was checked after deletion and found out that even though the branch is deleted, its last commit (SHA) exists.

![alt text](image-3.png)

4. The deleted branch was recovered using the commit hash.

- The deleted branch was recovered smoothly with its existing content.

![alt text](image-4.png)

![alt text](image-5.png)

---
