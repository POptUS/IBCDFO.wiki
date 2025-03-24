# Main Branch: Production-Ready Code

- Contains thoroughly tested, stable, and optimized code.
- Receives updates only after extensive testing.

# Develop Branch: Pre-Production Integration

- The `develop` branch serves as the primary branch for ongoing development.
- The starting point for new features.
- Where new features are tested before `main`
- Is an "infinite lifetime branch" 
- Serves as a staging area where code is integrated and refined before being considered for production.

# Feature Branch Workflow

## Creation
- Feature branches are created off of the `develop` branch.
- Each branch is focused on a specific idea or feature.
- Naming should follow `feature/<feature-name>`, `bugfix/<bugname>`, `docs/<documentation-change>`, `testing/<testing-name>`

## Development

- Features are developed and tested in isolation on their respective branches.
- Basic tests and code formatting requirements must be met before considering a merge.
- Feature branches must include tests covering the new functionality.

## Merge into Develop

- Once the feature branch passes basic tests and meets formatting standards, it is merged back into the `develop` branch.
- Other team members should try to avoid adding additional features or enhancements directly to `develop`.

# Pre-Main Branch Testing and Optimization

- A release branch is taken from `develop` to be merged into `main`.
- An extensive testing suite is run on the release branch.
- These tests includes additional functions being optimized and increased optimization budgets (to test tail behavior where many issues arise).
- Only after these rigorous tests pass can we merging into the `main` branch.
- Such merges into `main` must be approved by another developer.
- All merges into `main` should include a tag or version number.