**Jared:** The main design goal for this workflow is to help us ensure that all commits in the `main` branch are fully tested and verified releases.  Therefore, users who choose to use IBCDFO via clone should be able to use within reason any of the commits on `main` for their important research.  We do **not** intend to support a history of releases and, therefore, hope that users will make the sensible decision to always start with the latest commit on `main`.  Users who cannot use the latest commit should contact developers to determine an acceptable workaround.

# Main Branch: Production-Ready Code

- Contains thoroughly tested, stable, and optimized code.
- Receives updates only after extensive testing.

**Jared**: Should we mention that it is protected and only a certain few can alter it?  Are hot fixes directly on `main` allowed (e.g., fixing a bug or updating a GH action version)?

# Develop Branch: Pre-Production Integration

- The `develop` branch serves as the primary branch for ongoing development (**JARED**: for work that has advanced enough that developers believe that it should likely be included in a release).
- The starting point for new features. (**Jared**: Mentioned below and it seems more appropriate there).
- Where new features are tested before `main`
- Is an "infinite lifetime branch" 
- Serves as a staging area where code is integrated and refined before being considered for production.

**Jared**: Is this branch protected?  Are people allowed to commit to it directly as part of fixing integration issues?  "being considered for production" implies that some work on the branch might be abandoned.  Is this true?  If so, how will this branch be maintained clean so that abandoned work doesn't end up in `main`?  This could become more of an issue if significant time passes between `develop` being merged into `main`.  Also, if feature branches are based off of `develop` instead of `main`, then they could inadvertently bring abandoned commits into other branches (even if such abandoned commits were cleaned upstream of the feature branch's base).

# Feature Branch Workflow

## Creation
- Feature branches are created off of the `develop` branch.
- Each branch is focused on a specific idea or feature.
- Naming should follow `feature/<feature-name>`, `bugfix/<bugname>`, `docs/<documentation-change>`, `testing/<testing-name>`

**Jared:** Mention that ideally these branches should be designed so that they don't exist for too long (i.e., ask developers to consider if large tasks can be decomposed into smaller tasks, each of which is developed on a single short-lived feature branch)?

## Development

- Features are developed and tested in isolation on their respective branches.
- Basic tests and code formatting requirements must be met before considering a merge into `develop`.
- Feature branches must include tests covering the new functionality.

**Jared:** Move last two into a code review portion of next subsection?

## Merge into Develop

- Once the feature branch passes basic tests and meets formatting standards, it is merged back into the `develop` branch.
- Other team members should try to avoid adding additional features or enhancements directly to `develop`.

**Jared:** Is merge by PR only?  If so, are there code review requirements here?  On other projects, we've suggested that people make PRs as soon as possible (marked as DRAFTs) so that any discussions related to that work could be recorded in the PR.  Would that be useful for you all?

# Pre-Main Branch Testing and Optimization

- A release branch is taken from `develop` to be merged into `main`.
- An extensive testing suite is run on the release branch.
- These tests includes additional functions being optimized and increased optimization budgets (to test tail behavior where many issues arise).
- Only after these rigorous tests pass can we merging into the `main` branch.
- Such merges into `main` must be approved by another developer.
- All merges into `main` should include a tag or version number.

**Jared:** Do you want to insist on certain names for these release branches?  Sometimes review work like this can suffer from tunnel vision that focuses on just the changes themselves.  Should this work also include tasks that focus on the repo or distribution at a higher level.  For instance, should the documentation or examples be reviewed to ensure that they are still sufficient, consistent, and correct?  Is this a good time to review if certain legal info (e.g., dates?) need to be updated?  If we allow for hot fixes into `main`, then perhaps `main` should be merged into `develop` before the release branch is started.  I understand that working with a "rolling version" might be perfectly sufficient for development.  But how does this work with the need to version Python packages for (at the very least) PyPI?  Perhaps we could specify here what the versioning scheme should be.  Does this imply that we should upload new versions of all Python packages to PyPI and confirm that those have been updated correctly?