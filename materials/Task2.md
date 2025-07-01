# Removing sensitive data from a repository, remove them from the entire history

[Github Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

**Workflow :**

```mermaid
flowchart TD
    A[Initialize Git Project] --> B[Commit & Push with config.js in feature3]
    B --> C[Merge feature3 into main and PR to dev]
    C --> D[Realize config.js has sensitive data]
    D --> E[Install git-filter-repo]
    E --> F[Clone fresh copy of repo]
    F --> G[Run git-filter-repo to remove config.js]
    G --> H[Force push cleaned branches]
    H --> I[Verify removal from main, feature3, PR]
    I --> J[Rotate/revoke leaked secret]
    J --> K[Optional: Contact GitHub Support]
    K --> L[Notify collaborators to rebase their branches]

    subgraph Risks
        R1[GitHub PR diffs may cache old data]
        R2[Forked repos may still have secrets]
        R3[Cloned copies must be cleaned]
        R4[Merged branches can reintroduce history]
    end

    L --> Risks
```

1. Initialized git to a project.

![alt text](image-12.png)

2. Created a README file and pushed to the remote repo with default branch as `dev`.

![alt text](image-13.png)

3. Created a `app.js`, `feature.txt` and `config.js` and committed it and pushed to the `feature3` branch. The `config.js` was mistakenly commited which contained API key which could cause several isssues. Therefore the sensitive data from the repository should be removed.

![alt text](image-15.png)

![alt text](image-6.png)

![alt text](image-16.png)

---

4. The `config.js` containing the sensitive API key was accidentally committed and pushed to GitHub.

![alt text](image-19.png)

5. The `feature3` branch was also merged to `main` branch. Now the `main` branch also consits of the `config.js` file.

![alt text](image-17.png)

6. A pull request to merge `feature3` to `dev` branch was also made.

![alt text](image-10.png)

![alt text](image-11.png)

7. The `git-filter-repo` tool was installed.

![alt text](image-18.png)

8. Issue arised while doing with the local repo.

```
git filter-repo
```

needs to run on a fresh clone of the repository one without complicated reflog history or other active development, to avoid unintended corruption.

![alt text](image-20.png)

9. The github repository of the project was cloned and a `git-filter-repo` command was run to remove `config.js` from every commit in all branches.

![alt text](image-21.png)

10. `git push origin --force` was used to force push cleaned branches to Github.

![alt text](image-22.png)

11. The `config.js` file which contained the sensible data was removed from the remote github repository and also from the pull request.It was removed from both the `main` and `feature3` branch.

![alt text](image-23.png)

![alt text](image-24.png)

Even if it is deleted from Git, the secret was already leaked so it must be revoked or rotated from the service provider.

Also the PR should be cleaned since Github may still cache diffs which is staged files.

To remove data fully from GitHub, GitHub Support portal should also be contacted.

---

There may be situation where removing the sensitive data may not work such as:

1. GitHub may still cache diffs in pull requests.

2. If a fork of the repository exists and it still contains sensitive data, the secret will remain in that fork.

3. The clones of the repository will also contain the sensitive data. It needs to be cleaned.

4. Collaborators must rebase, not merge, any branches they created off of the old repository history. One merge commit could reintroduce the history with sensitive data.

---
