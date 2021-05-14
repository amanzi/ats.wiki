# Regression Tests

Developers should strive to include at least one new or modified test for each new process capability added to the code. Tests are maintained in a [separate repo](https://github.com/amanzi/ats-regression-tests/).

## Test design guidelines

Test should be kept to under a minute of total runtime, and should prefer to be on a single core, unless they also add a new parallelization aspect which should be tested with a single (or as few as possible) test on multiple cores.  Recognize that many users develop on laptops with at most two physical cores, so parallel tests should try to stay small and short.  It is preferable to run two tests -- one parallel and extremely short (2-3 time steps even) and a second longer and serial to test any given capability.

Note that new tests are often fragile.  Floating point roundoff issues, compiler differences, and (especially) blas/lapack implementation differences often result in machine-precision level changes in answers.  These changes often cause drift in the final answer, especially if time stepping is adaptive (some timestep takes one more nonlinear iteration, which results in different timestep size records and different answers).  For tests which would normally use adaptive time stepping, be sure to use the `--save-dt-history` option of the regression test suite.  Try to run new tests on multiple machines to ensure that tolerances are reasonable (David Moulton and Ethan Coon can help with this if you do not have access to multiple machines).

## Using the test harness to run the tests

The test harness is built in python3, and requires the h5py package (to load checkpoint files) and numpy, along with a few other built-in packages.  It is distributed as a part of ATS (in [tools/testing/](https://github.com/amanzi/ats/tree/master/tools/testing).  The driving script is distributed in the regression test repository.  Tests can be run in two ways, via ctest and the standard Amanzi build system, or directly in python.

### Download the test repository.

Note that the [ats-regression-tests repo](https://github.com/amanzi/ats-regression-tests/) is also a submodule of the ATS repo, which itself is a submodule of the Amanzi repo.  Therefore, you get this the first time you install Amanzi via bootstrap, located at:

    $AMANZI_SRC_DIR/src/physics/ats/testing/ats-regression-tests

Alternatively, you can clone it directly:

    git clone https://github.com/amanzi/ats-regression-tests.git

### Run the test suite.

The test suite can be run in two ways.  The first is simply using standard ctest -- the tests are added via cmake in standard Amanzi-ATS configuration.  So after Amanzi-ATS is configured and built via bootstrap, one can simply:

    cd $AMANZI_BUILD_DIR
    make test

Alternatively, the test suite can be run manually in python.  Note that the ats-regression-tests suite is copied into the build directory so that all things are done "out of source."  The result of this is that running through `make test` and running directly in the source directory run _different copies_ of the test suite.  After bootstrap is run, the tests exist both at `$AMANZI_BUILD_DIR/src/physics/ats/testing/ats-regression-tests` and `$AMANZI_SRC_DIR/src/physics/ats/testing/ats-regression-tests`.

To run the test manually:

    cd $AMANZI_SRC_DIR/src/physics/ats/testing/ats-regression-tests
    python regression_tests.py .

Or to run a single test or suite of tests:

    python regression_tests.py 02_richards -t infiltration_fv


## Adding a new test





