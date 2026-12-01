# GitHub Publishing Checklist

This working tree is a local Git repository on branch `main`. It has not been pushed.

## Why no remote is configured

- The connected GitHub account lookup returned no accessible repositories for this session.
- The available GitHub connector exposes repository listing/search, file and Git-object operations, but no repository-creation operation.
- No repository URL was supplied in the task.

Therefore the remote repository name/visibility cannot be guessed. The local project is ready to push after a destination exists.

## Recommended publication path

1. Create an **empty private repository** in the intended GitHub account/organisation (private by default because the repo contains full team names and project planning data).
2. Confirm that the team has approved publishing the team roster and workstream assignment.
3. From this repository root, run:

```bash
git remote add origin https://github.com/<owner>/<repository>.git
git push -u origin main
```

4. Check the default branch is `main`; protect the baseline after the team accepts D-02.
5. Do not mark D-02 approved merely because it is visible on GitHub. Record M1 review/sign-off separately.

## Suggested GitHub repository metadata

- Repository name: `Project_AMAN`
- Description: `Project AMAN — W1-AE-01 system architecture baseline, coordinate frames and draft interface contracts.`
- Visibility: Private (recommended until team publication approval)
- Default branch: `main`
- Initial tag after M1 approval only: `P0-D02-v1.0` (do not create this tag while the artifact is still draft)
