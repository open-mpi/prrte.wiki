# Wiki page for capstone24 

This wiki has various odds and ends and ideas to help with the Univ. Louisville capstone24 project.

## Developer related links

* [Open MPI top level](https://docs.open-mpi.org/en/main/)
* [Open MPI developer specific](https://docs.open-mpi.org/en/main/developers/index.html).  Note the code style section.
* [PRRTE developer specific](https://docs.prrte.org/en/latest/developers/index.html)
* [Open MPI Git submodules wiki](https://github.com/open-mpi/ompi/wiki/GitSubmodules)
* [One pretty good, free GIT reference](https://git-scm.com/book/en/v2)

## Smoke testing

After building Open MPI, and making sure that you've prepended the folder where you installed the MPI compiler scripts like ```mpicc``` to your PATH, you can try to build the example codes in the top level ```examples``` folder.  To test that they work try things like
```
./hello_c
mpirun -np 2 ./hello_c
mpirun -np 2 ./ring_c
mpirun -np 2 ./connectivity_c
```
work.

[MPI4PY](https://github.com/mpi4py/mpi4py) .  MPI4PY has an extensive set of tests of an MPI implementation via the Python MPI bindings.
There's a script in our project odds-and-ends repo that can be used to build MPI4PY against your MPI build, and run the testsuite using different numbers of processes.  A script to use for building MPI4PY and running smoke tests of the package is at https://github.com/hppritcha/capstone24_misc/blob/main/scripts/install_mpi4py.sh .  Note you do not need to rebuild MPI4PY unless you make changes to Open MPI (and hence its libraries).  So you may want to make a second script which only runs the tests.

## Opening PRs against the project main development branches for PRRTE

Assuming here that we went with using _capstone_devel_ for the branch where the team's work will first be staged:
1. In your Open MPI workarea, move to the 3rd-party/prrte folder and create and checkout a branch
1. Make any changes
1. From top level of the repo do the steps to install the OMPI package
1. Run make distcheck
1. Build/run MPI4PY testsuite
1. If things seem to work, follow instructions in the [project home wiki](https://github.com/open-mpi/prrte/wiki/Capstone24-home-wiki) for opening a Pull Request (PR) against _capstone_devel_  of the capstone fork of PRRTE, otherwise go back to step 2 and repeat.
1. Check that CI passes, if not go back to step 2.
1. Once the PR is merged into the capstone PRRTE fork, open a PR against the _capstone_devel_ branch of the capstone fork of OMPI to advance the PRRTE submodule SHA to include the PRRTE changes

## Opening PRs against the project main development branches for Open MPI
1. In your Open MPI workarea, create a branch in the top level folder
1. Make any changes
1. Do the steps to install the OMPI package
1. Run make distcheck
1. Build/run MPI4PY testsuite'
1. If things work well proceed on otherwise go back to step 2.
1. Open a PR against the _capstone_devel_ branch in the capstone fork of OMPI
1. Check that CI passes.  If not, got back to step2.
1. Merge in to capstone_devel branch in the capstone fork of OMPI

## Debugging

## Papers and docs to read first

* [Open MPI: Goals, Cocept, and Design of a Next Generation MPI Implementation](https://link.springer.com/chapter/10.1007/978-3-540-30218-6_19)
* [Open MPI BOF from SC 23](https://www-lb.open-mpi.org/papers/sc-2023/Open-MPI-SC23-BOF.pdf) - useful to learn what's been going on recently with the Open MPI project.
* [One pretty good, free GIT reference](https://git-scm.com/book/en/v2) - For the project, please review this section on submodules.
