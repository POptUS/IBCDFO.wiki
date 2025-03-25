The main design goal for this workflow is to help us ensure that all commits in the `main` branch are fully tested and verified releases.  Therefore, users who choose to use IBCDFO via clone should be able to use within reason any of the commits on `main` for their important research.  We do **not** intend to support previous releases and, therefore, hope that users will make the sensible decision to always start with the latest commit on `main`.  Users who cannot use the latest commit should contact developers to determine an acceptable workaround.

# Main Branch: Production-Ready Code

- Contains thoroughly tested, stable, and optimized code.
- Receives updates only after extensive testing.
- The `main` branch will be protected. Only normal releases and hotfixes for critical bugs are allowed to go directly to `main`.

# Develop Branch: Pre-Production Integration

- The `develop` branch serves as the primary branch for work that has advanced enough that developers believe that it should likely be included in a release.
- Team members should avoid adding additional features or enhancements directly to develop. (Merge into `develop` should be only by PR.)
- Where new features are tested before `main`
- Is an "infinite lifetime branch" 
- Serves as a staging area where code is integrated and refined before being considered for production.
- The branch will be protected, and should have feature branches used for most issues, including integration/testing/documentation. 
- Every effort will be taken to ensure `develop` does not contain abandoned work (which should not be pulled into `main`)

# Feature Branch Workflow

## Creation
- Feature branches are created off of the `develop` branch.
- Each branch is focused on a specific idea or feature.
- Features are developed and tested in isolation on their respective branches.
- Naming should follow `feature/<feature-name>`, `bugfix/<bugname>`, `docs/<documentation-change>`, `testing/<testing-name>`
- These branches should be designed to be relatively short lived. Consider breaking larger tasks into smaller tasks to be pulled into `develop`.

## Merge into Develop

- Basic tests and code formatting requirements must be met before considering a merge into `develop`.
- Feature branches must include tests covering the new functionality.
- Once the feature branch passes basic tests and meets formatting standards, it is merged back into the `develop` branch.
- Other team members should try to avoid adding additional features or enhancements directly to `develop`.
- Make PRs early in the development cycle and mark them as drafts. This allows better discussions of work.

# Pre-Main Branch Testing and Optimization

- Ensure any hotfixes that might be on `main` are pulled into `develop`.
- A release branch is taken from `develop` to be merged into `main`. 
- An extensive testing suite is run on the release branch.
- These tests includes additional functions being optimized and increased optimization budgets (to test tail behavior where many issues arise).
- Only after these rigorous tests pass can we merging into the `main` branch.
- Such merges into `main` must be approved by another developer.
- All merges into `main` should include a tag or version number. We use semantic version numbering
- When pulling into `main`, review documentation and examples are sufficient, consistent, and correct. 
- When `main` is updated, update packages on PyPI (and elsewhere) as needed.