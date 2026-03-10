**This is a rough draft.  The contents are likely wrong and will likely change.**

# Versioning
We assume that the repository will only include one Python package.

To reduce the complexity of managing software versions and to simplify the 
release process, a single version identifier will be assigned to the entire
repository rather than designating, for example, a version identifier to the 
IBCDFO Python package and a potentially different version identifier to the 
MATLAB code.

Note that for this scheme a release might include changes to only one component
of the repository (e.g., MATLAB code), but that the change in version identifier
will be applied to all components in the repository (e.g., the unaltered Python
package).

* Only commits on the `main` branch can be considered for release
* Version identifiers are strings that adhere to semantic versioning
* Release commits will be tagged using `vX.Y.Z` in accord with `setuptools_scm`
  requirements

## Python
Our goal is to adhere to standard versioning practices of the Python community,
which drives the versioning scheme of the whole repository.  The version of the 
IBCDFO Python package is managed automatically by the integration of
`setuptools_scm` in the package.  In particular, the version identifier for 
distributions constructed from tagged commits will automatically be set to the 
tag's name.  Only these distributions should be distributed officially.

## MATLAB
The MATLAB code is not bundled into a package and users use the code by creating
a local clone of the repository and ideally checking out the latest commit on
`main`.  Therefore, there is not a strong notion of version nor of a release.
Referencing the git hash of the commit used should be sufficient.

# Release procedure
When a particular commit on `main` is deemed a release,
* Determine the new version string needed for the release,
* Create a new release issue
  * Content could be seeded from previous release's issue
  * All gatekeepers should converge on set of high-level tasks/goals for release
  * Create an issue for each approved task and add link to issue the release issue
  * As work proceeds, a link to each PR can be placed next to its associated Issue's link
* Review all git submodules (e.g., `MINQ`) and their stated versions to see if they need
  updating and address on a feature branch
* Review all external dependencies and their stated versions to see if they need
  updating and address on a feature branch
  * [Python version support](https://devguide.python.org/versions)
  * [Numpy version support](https://numpy.org/neps/nep-0029-deprecation_policy.html#support-table)
  * [Scipy version support](https://docs.scipy.org/doc/scipy/dev/core-dev/index.html#building-binary-installers)
  * Check `pyproject.toml` including Python version classifiers
  * `tox.ini`
* Modernize all repository actions in accord with changes to supported versions and updated GH action infrastructure
  * [Supported action runner images](https://github.com/actions/runner-images)
* Review all documentation associated with the repository including examples to
  determine if any updates still need to be made and address on a feature branch
  * Sphinx/RTD User and Developer Guides
  * Jupyter book examples
* Review README including badges for necessary cleaning/updates
  * New references?
  * Update citation?
  * Check links
* Confirm continued adherence to all binding requirements (e.g., xSDK)
* Confirm that all actions run on the proposed commit
* Perform any review of the action logs deemed necessary based on the changes
  included in the release 
* Perform any review of the artifacts created by the actions deemed necessary
  based on the changes included in the release
* Perform all MATLAB-specific verifications needed
* Tag the commit in accord with the above specifications and indicate if the 
  release included changes to MATLAB, Python, or both.

**TODO**
* Should Sphinx docs only be built for public release of RTD on releases or on every commit on `main`?
* Should Jupyter book only be built for public release of RTD on releases or on every commit on `main`?

## Python
If the changes in the release do **not** include changes to the IBCDFO Python
package, then no actions are needed.  While users can access and use such
"repeat" versions of the package through a local clone, the majority of users,
who we assume will install directly from PyPI with `pip install`, will not be
exposed to them.  They will potentially see, however, skipped versions in the 
package's publication history on PyPI.

Otherwise,
* confirm that the action that produces and tests the release's distributions
  passed with no errors or warnings
* review the log that created the release's distributions and inspect the
  contents to ensure that they are minimal and include the LICENSE file
* upload the distributions to the test PyPI server and have various developers
  download the source distribution and universal wheel for manual testing on a
  variety of systems and with different Python versions
* upload the distributions to the actual PyPI server, review the package's
  webpage on PyPI, and repeat tests on a variety of systems using a variety of
  Python versions.

## MATLAB
If the changes in the release do **not** include changes to the IBCDFO MATLAB
code base, then no actions are needed.  Otherwise,

* confirm that the MATLAB test actions are passing
* Have various developers checkout clean clones of the repository and manually
  testing on a variety of systems and with different MATLAB versions