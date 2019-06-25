# Testing
## Github
All pull requests must be reviewed and approved before merging with main. The ideal pull requests contains only relevant commits with useful subjects (`Allow use of nested aggregates` vs `changes`)
## Travis
All pull requests are automatically tested using [travis-ci](https://travis-ci.org/souffle-lang/souffle/). An initial code style test is performed using clang-format. Next a set of tests, equivalent to running `make check` locally, are run on Ubuntu 16.04 and OSX, with gcc and clang. These tests are further divided into categories to ensure completion within travis timeouts. An additional test is run with Ubuntu 16.04 using 64bit RamDomains. A final set of tests checks that install, deployment, and documentation work as intended.

All travis tests can be enabled for forked repositories.
## Jenkins
A more comprehensive suite of tests is run on soufflé-lang servers covering a wider range of OS and compiler combinations. These tests also run clang-tidy as a linter, and run a code coverage analysis.

## Codecov
Code coverage results from the Jenkins tests are passed to [Codecov](https://codecov.io/gh/souffle-lang/souffle) for further evaluation.

# Deployment
## Github
Builds from a successfully merged pull request will be added to the souffle-lang repositories on the Github [Releases page](https://github.com/souffle-lang/souffle/releases/).
## Bintray
Builds from a successfully merged pull request will be added to the souffle-lang repositories on [BinTray](https://bintray.com/souffle-lang).