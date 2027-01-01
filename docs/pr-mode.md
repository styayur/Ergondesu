# PR Mode

On Fleet format and refactor runs, `--open-pr` requests application and publication. It requires the relevant [host grants](SECURITY.md), including Publish. Default fleet
transformation commands only create a preview and evidence bundle.

PR mode enforces:

- one repository per branch;
- one repository per pull request;
- no force push or history rewrite;
- clean-tree policy before apply;
- verification and diff-budget checks before commit;
- optional GitHub integration through the local `gh` CLI.

When `gh` is missing, publication returns `Unavailable` before staging or pushing. Local changes, the branch and the report may already exist. A failure during `gh pr create` can leave a pushed branch. Check the PR outcome separately from the transformation result.

PR titles default to:

```text
chore(codeforge): safe refactoring pass
```

or:

```text
refactor: verified structural cleanup
```

The generated body lists the report path, transformation classes and verification categories. Check that the report path is suitable for publication. Add useful context and any relevant benchmark or risk details separately.
