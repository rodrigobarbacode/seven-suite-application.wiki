Here are some conventions and best practices for writing clear and meaningful Git commit messages, including prefixes, content structure, and examples:

## **Git Commit Message Conventions**

### **1. Prefixes**
Using prefixes helps categorize the type of change at a glance. Here are some commonly used prefixes:

- **`feat:`** For adding new features or functionality.
  - Example: `feat: add user authentication`
  
- **`fix:`** For bug fixes.
  - Example: `fix: resolve issue with login timeout`
  
- **`chore:`** For maintenance tasks, refactors, or minor updates that don’t affect functionality (e.g., updating dependencies, formatting code).
  - Example: `chore: update npm dependencies`
  
- **`refactor:`** For code changes that neither fix a bug nor add a feature (e.g., refactoring code for better readability).
  - Example: `refactor: improve user controller logic`
  
- **`docs:`** For documentation changes.
  - Example: `docs: update installation guide in README`
  
- **`test:`** For adding or updating tests.
  - Example: `test: add unit tests for login module`
  
- **`style:`** For formatting changes (e.g., indentation, spaces, linting) that don’t affect the code’s logic.
  - Example: `style: fix code indentation in main.js`
  
- **`perf:`** For performance improvements.
  - Example: `perf: optimize query performance on user profile page`
  
- **`build:`** For changes that affect the build system or external dependencies (e.g., Webpack, NPM).
  - Example: `build: configure webpack for production mode`
  
- **`ci:`** For changes to CI configuration files and scripts (e.g., GitHub Actions, CircleCI, TravisCI).
  - Example: `ci: add GitHub Actions for running tests`

- **`revert:`** For reverting a previous commit.
  - Example: `revert: undo changes to user session handling`

### **2. Commit Message Structure**
A well-structured commit message contains:
- **Title (required)**: Short, concise summary of the change, limited to 50 characters.
- **Body (optional)**: A more detailed explanation, providing context for why the change was made. Include:
  - **What**: Explain the change and what part of the system it affects.
  - **Why**: The reason or motivation behind the change.
  - **How**: Explain how the problem was solved, if necessary.
- **Footer (optional)**: Can include links to related tickets (e.g., Jira, GitHub Issues) or breaking changes.

#### **Example Commit Message Structure**
```bash
feat: add user authentication via OAuth2

This commit adds OAuth2-based user authentication for the app, allowing
users to log in using their Google accounts. This replaces the old
username/password method, simplifying the login process.

BREAKING CHANGE: The old login endpoint has been deprecated and removed.

Fixes #1234
```

### **3. Commit Message Length**
- **Title (50 characters max)**: Summarize the change in a way that's easy to scan.
- **Body (wrap at 72 characters)**: Write a detailed explanation if necessary, but keep lines short for readability.
- **Footer**: Use the footer for references or to mention related issues/tickets.

### **4. Examples of Common Commit Messages**
- **Feature addition**:
  ```bash
  feat: implement new payment gateway integration
  ```
  
- **Bug fix**:
  ```bash
  fix: resolve issue with session persistence on page reload
  ```

- **Refactor**:
  ```bash
  refactor: reorganize components in the user module
  ```

- **Documentation**:
  ```bash
  docs: update contribution guidelines
  ```

- **Test**:
  ```bash
  test: add integration tests for user login flow
  ```

- **Performance improvement**:
  ```bash
  perf: optimize API response time for the dashboard
  ```

### **5. Useful Tips**
- **Write in the imperative mood**: This describes what the commit does when applied. For example, "fix bug" instead of "fixed bug."
- **Avoid generic messages**: Avoid commit messages like `update`, `fix bug`, or `small changes`. Be specific and provide context.
- **Keep commits small and atomic**: Each commit should focus on one specific change or issue. If you need to introduce multiple changes, consider making separate commits for each.
- **Link to issues**: If your commit addresses or closes a specific issue, reference it in the footer of your commit message. For example, `Fixes #123` automatically closes the issue when merged.

By following these conventions, you'll maintain a clear and meaningful Git commit history that helps your team understand the changes and the reasoning behind them.