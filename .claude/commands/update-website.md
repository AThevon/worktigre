# update-website

Updates the official wt-site website after changes to the worktigre package.

## Instructions

Follow these steps:

### 1. Review the recent worktigre changes

- Read the recent commits with `git log --oneline -10`
- Spot the important changes (new features, bug fixes, behavior changes)
- Read `wt.sh` to understand the current features
- Read `README.md` for the current package documentation

### 2. Go to the wt-site project

- Go to the `../wt-site` folder (relative to the current worktigre project)
- Check that you are on the main branch and that the repo is up to date with `git pull`

### 3. Create a branch for the changes

- Create a new branch with a descriptive name based on the changes, for example `update-docs-v1.x.x` or `sync-website-[feature]`

### 4. Update the website

Review and update the following files according to the changes found:

**Homepage** (`src/app/page.tsx` or similar):
- Update the highlighted features
- Refresh the examples if needed
- Check that the version badges are correct

**Documentation** (`docs/` or `src/app/docs/`):
- Update the command documentation
- Add or edit usage examples
- Document new options or flags
- Update the install instructions if needed

### 5. Commit and push

- Commit with a clear message describing the updates
- Push the branch to the remote

### 6. Create the pull request

- Use `gh pr create` to create a PR
- The title must be descriptive (e.g. "docs: sync website with worktigre v1.4.0 changes")
- The body must list the changes made to the website

## Important notes

- Always check that the website builds before creating the PR
- Do not change the style or the design unless explicitly asked
- Focus on content and documentation
- Return the PR URL at the end
