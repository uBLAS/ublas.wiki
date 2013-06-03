uBLAS development wiki
----
This is the uBLAS development wiki that is used for exchange of ideas, development management and task planning.

Guidelines:
===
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

* [[ublas_feature0009_general_indirect_containers]]: Support general indirect containers

