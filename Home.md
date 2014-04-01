Boost.uBLAS R&D Wiki
----
This is the uBLAS Research and Development Wiki that is used for exchange of ideas, development management and task planning.

Guidelines:
===

Compiling and running the unit tests:
---
The following will download all boost libraries from from github.com/boostorg and will setup a basic system for uBlas development :

```bash
# 1. Setup git
# On OS X, Linux:
git config --global core.autocrlf input
# On Windows:
git config --global core.autocrlf true

# 2. Clone the modular-boost repository
git clone https://github.com/boostorg/boost modular-boost
cd modular-boost

# 3. Replace the default git repository with the ublas dev repository:
# Edit .gitmodules and change:
# url = ../ublas.git
# to
# url = https://github.com/uBLAS/ublas.git

# 4. Sync and clone all the submodules
git submodule sync
git submodule update --init --recursive 

# 5. Build boost.build
./bootstrap.sh

# 6. put the b2 executable somewhere in your PATH

# 7. Run the uBlas tests:
cd libs/numeric/ublas/test
b2
```
From now on you can work in modular-boost/libs/numeric/ublas using regular git commands

Most common git commands:
---
Non invasive:
```bash
# List all branches (remote and local): ublas branches start with ublas_
git branch -a
```

```bash
# Checkout (switch) to a branch
git checkout ublas_sandbox0001_github_playground
# Checkout master
git checkout master
```
```bash
# View changed files in the working directory
git status
```

```bash
# View changes to tracked files:
git diff
```

Invasive:

```bash
# To pull (download) all submodules in modular-boost: (Make sure you are in the modular-boost directory and not in any submodule):
git submodule foreach git pull
```

```bash
# To pull (download) only ublas
# change directory to .../ublas
git pull
```

```bash
# Add a file to git tracking
git add -p <file>
```

```bash
# Commit changes (mark them for pushing)
git commit -am "This is a test commit"
```

```bash
# Push (Upload) your changes to remote
git push
```

Fetching from upstream (boostorg/uBLAS):
---
Those instructions apply only to core uBlas developers and is a facility to fetch any modifications that might happen ( that shouldn't) on the boostorg/ublas repo.
```
# First create an upstream remote:
git remote add ublas_upstream https://github.com/boostorg/ublas
#make sure you are in master:
git checkout master
# Fetch from upstream to master:
git fetch ublas_upstream
# Merge to master:
git merge ublas_upstream/master
```
uBLAS resources:
---
Documentation is available at these addresses:
* the latest official documentation on boost.org: http://www.boost.org/doc/libs/release/libs/numeric/ublas/doc/index.htm
* the reference API documentation: www.boost.org/doc/libs/release/libs/numeric/ublas/doc/html/
 
Depending on your familiarity with uBLAS you may want to consult the effective uBLAS wiki and Gunter Winkler's examples:

http://www.crystalclearsoftware.com/cgi-bin/boost_wiki/wiki.pl?Effective_UBLAS

http://www.guwi17.de/ublas/index.html
 
http://www.guwi17.de/ublas/examples/

General guidelines:
---
For a bugfix or a feature to be acceptable into the uBLAS source code it must:

1. Have appropriate regression tests. A good example can be found at https://github.com/uBLAS/ublas/blob/ublas_develop/test/test_assignment.cpp. A test/test_xxx.cpp file is probably the start of any new feature development.
2. Performs on par or better than the respective feature of a high performance library (Intel MKL, ACML, Eigen3, GotoBLAS)


Branches:
------
* [[ublas_feature0001_vector_view]]: Shallow dense vector view 

* [[ublas_feature0002_matrix_view]]: Shallow dense matrix view

* ublas_feature0003_directory_structure_update : **DONE** in ublas_develop

* [[ublas_feature0004_fast_matrix_multiplication]]: Fast matrix - matrix multiplication 

* [[ublas_feature0005_algorithms_infrastructure]] : Algorithms infrastructure

* [[ublas_feature0006_c_blas_interface]] : uBLAS C interface for BLAS routines

* [[ublas_feature0007_distributed]]: Distributed uBLAS

* [[ublas_feature0008_quickbook_documentation]]: Tutorial documentation

* [[ublas_feature0010_ide_dev_support]]: IDE support for the uBLAS developers

* [[ublas_bugfix0001_fix_tests]]: Test suite lifting (continuing effort)

* [[ublas_bugfix0002_fix_banded_tc7549]]: Banded matrix layout correction.

