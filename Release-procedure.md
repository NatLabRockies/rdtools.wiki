Begin testing on the `development` branch once it is determined a release is appropriate. The recommended testing procedure (if you are using conda) is:
1. Create a new virtual environment to check pyhon 2.7 compatibility (in this case called test_env) with matplotlib, jupyter, and pip: `conda create -n test_env pip jupyter matplotlib python=2.7`
2. First check the minimum requirements. Start by temporarily modifying `setup.py` by changing all items in `INSTALL_REQUIRES` to the form `package == version` (replacing `>=` with `==` in most cases)
3. Switch to the test environment: `source activate test_env` on mac/linux or `activate test_env` on windows
4. From the Rdtools directory run `pip install .`
5. Run tests `tests/run_tests` or `pytest`
6. Launch the example notebook (from within the virtual environment!) and test that it works as expected
7. Now check the upper limits of the requirements. Change `setup.py` back to it's original form. (You could discard changes with git.)
8. Making sure you are still in `test_env`, run `pip install -U --upgrade-strategy eager .` This will update any packages possible
9. Run tests `tests/run_tests` or `pytest`
10. Launch the example notebook (from within the virtual environment!) and test that it works as expected
11. Repeat the above steps for python 3 by changing step 1 to `conda create -n test_env pip jupyter matplotlib python=3.6`
12. Repeat the above steps on both Mac and Windows platforms.

If both sets of tests and notebook runs pass, open a pull request into master. Once the developers agree that the release is ready, author a release numbered according to [semantic versioning](http://semver.org/) on github.

To upload the new release to PyPI:
1. Download and unpack the archive of the [release](https://github.com/NREL/rdtools/releases) from github.
2. From the rdtools directory you just unpacked, run `python setup.py sdist`
3. Run `twine upload dist/*`