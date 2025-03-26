The main design goal for this workflow is to help us ensure that all commits in the `main` branch are fully tested and verified releases.  Therefore, users who choose to use IBCDFO via clone could use any of the commits on `main` for their important research.  However, we do **not** intend to support previous releases and, therefore, hope that users will always start with the latest commit on `main`.  Users who cannot use the latest commit should contact developers to determine an acceptable workaround.

# Main Branch: Production-Ready Code

- Contains thoroughly tested, stable, and optimized code.
- Receives updates only after extensive testing.
- The `main` branch will be protected. Only normal releases and hotfixes for critical bugs are allowed to go directly to `main`.

# Develop Branch: Pre-Production Integration
The `develop` branch is an "infinite lifetime branch" that serves as the primary branch for work that has advanced enough that developers believe that it should likely be included in a release.  In particular, it is where new features are tested before being brought into `main` and serves as a staging area where code is integrated and refined.

- The branch will be protected and it should only be updated by merging in feature branches via PR.
- Every effort will be taken to ensure `develop` does not contain abandoned work (which should not be pulled into `main`)

# Feature Branch Workflow

## Creation
- Feature branches are created off of and merged into the `develop` branch.
- Each branch is focused on a specific idea or feature with names following `feature/<feature-name>`, `bugfix/<bugname>`, `docs/<documentation-change>`, `testing/<testing-name>`
- Features are developed and tested in isolation on their respective branches.
- Ideally these should be relatively short lived. Consider breaking larger tasks into smaller tasks, each of which is developed on a separate feature branch.

**JARED**: If `develop` acts as a holding tank of many different lines of work, then I'm not sure if short-lived feature branches into `develop` makes any difference in terms of achieving continuous integration or easing code reviews.

## Merge into Develop

- Feature branches are subject to review prior to their merging into `develop`
  - All GitHub actions that confirm basic testing and code formatting requirements must be passing
  - Feature branches must include tests covering any new functionality
  - **JARED**: Acceptable and up-to-date documentation
- Make PRs early in the development cycle and mark them as drafts. This allows for better discussions of work and captures these discussions.

# Release Procedure

- Ensure any hotfixes that might be on `main` are pulled into `develop`.
- A release branch is taken from `develop` to be merged into `main`.
- Merges into `main` must be reviewed and approved by another developer.
  - Review documentation and examples are sufficient, consistent, and correct. 
  - Extra testing is run on the release branch including running optimizations on additional functions and using increased optimization budgets to test tail behavior where many issues arise.
- All merge commits on `main` should include a tag or version number. We use semantic version numbering.
- When `main` is updated, update packages on PyPI (and elsewhere) as needed.

**JARED:** Are we really creating a release branch from `develop` and merging that into `main` or are we just merging `develop` into `main`?   If a release branch, then what is its purpose?