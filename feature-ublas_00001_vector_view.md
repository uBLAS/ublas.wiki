A ```vector_view``` is a shallow container that can be used to represent vector data. A shallow container doesn't own the data it is referring to. It can only modify the values of this data.

An example implementation of a sparse view can be found here: https://github.com/uBLAS/ublas/blob/master/include/boost/numeric/ublas/experimental/sparse_view.hpp

See also: [[feature ublas_00002_fixed_matrix]]

Planned interface:
----
```c++
double *p = ...; // p is a pointer to some array in memory
ublas::vector_view<double> v(p, 1000); // Define a view of 1000 double elements

// Use it like a regular ublas vector:
for (auto i=0; i!=v.size(); i++)
   v(i) = i+22;
```

Branch source code:
----
https://github.com/uBLAS/ublas/tree/feature/ublas_00001_vector_view

