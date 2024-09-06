# GitHub Best Practices for Efficient Collaboration

## 1. Branch Management
- **Use `main` or `master` as the stable branch**: This branch should always reflect production-ready code. Any changes here should be thoroughly tested.
- **Feature branches**: For new features, bug fixes, or experiments, create separate branches (e.g., `feature/add-login`, `bugfix/fix-issue-123`). This keeps the main branch clean and avoids conflicts.
- **Naming conventions**: Use descriptive names for branches to quickly identify their purpose (`feature/login-page`, `hotfix/user-auth-bug`).
- **Avoid long-lived branches**: Regularly merge your work into `main` or `develop` to avoid large, hard-to-review changes.
- **Use pull requests (PRs)**: Create pull requests for branch merges. This allows for code reviews, testing, and discussions before changes are merged into the main branch.

## 2. Commit Practices
- **Make small, focused commits**: Each commit should ideally represent a single logical change. This makes it easier to debug, understand, and roll back changes if needed.
- **Write meaningful commit messages**:
  - **Title**: Summarize the change in 50 characters or less.
  - **Body (optional)**: Provide more context if necessary. Explain the "why" of the change, not just the "what."
  - Example:
    ```bash
    Fix login bug for expired sessions

    The session expiration handling logic was incorrect and caused users
    to be logged out prematurely. This fix updates the logic to ensure
    proper session expiry.
    ```
- **Commit frequently**: Committing often ensures that your changes are backed up and easy to track, but avoid committing unfinished or non-functional code.
- **Avoid committing large, unrelated changes**: This makes it hard to understand or revert individual changes.

## 3. Using Tags
- **Tagging for releases**: Use tags to mark release points (e.g., `v1.0.0`). Tags make it easy to find and refer back to specific versions of the codebase.
- **Annotated tags** (which contain extra information such as message, tagger, and date) are preferable for releases:
  ```bash
  git tag -a v1.0.0 -m "First release"
