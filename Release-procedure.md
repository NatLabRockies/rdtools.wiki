Once it is determined that a release is appropriate, follow these steps:
1. Make a branch from development labeled release/X.Y.Z, where X.Y.Z is the intended tag. (If master is ahead of the previous release, it may be appropriate create an intermediate branch off the last release, and open a PR to that to facilitate review of all changes.)
1. Update the changelog (there should be a pending.rst to modify:
    1. run `git shortlog -s -n A.B.C..` (Where A.B.C is the last tagged release) to find out who contributed to this release. List these names and github user names in the contributors sections of the changelog
    1. Update the changelog filename and header with the intended release and date
    1. update changelog.rst to point to the new file name
1. Create and activate a fresh virtual environment with the python version used for examples (in Oct. 2020 this is 3.7). From the rdtools directory run:
    * `pip install .`
    * `pip install -r requirements.txt`
    * `pip install -r docs/notebook_requirements.txt`con   
1. Run all example notebooks with the kernel associated with the virtual environment. Check for differences in example notebooks. Notebooks should have been run in PRs to development. But if there are any changes that are expected at this stage, change notebook kernels back to the root kernel, save and commit.

Then run the examples on the kernel associated with `notebook_test`.
1. Open a PR to master, ensure checks pass and docs are in order
1. Obtain an approving review for the PR.
1. Merge to master with a merge commit, do not squash.
1. Tag a release on master
1. Travis-ci should automatically deploy to pypi.
1. Update read the docs `stable` to point to the commit associated with the new release (only for stable releases)