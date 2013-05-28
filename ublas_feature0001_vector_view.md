A ```vector_view``` is a shallow container that can be used to represent vector data. A shallow container doesn't own the data it is referring to. It can only modify the values of this data.

See also: [ublas_feature0002_matrix_view]

Planned interface:
====
```c++
double *p = ...; // p is a pointer to some array in memory
ublas::vector_view<double> v(p, 1000); // Define a view of 1000 double elements

// Use it like a regular ublas vector:
for (auto i=0; i!=v.size(); i++)
   v(i) = i+22;
```

Branch source code:
====
[https://github.com/uBLAS/ublas/tree/ublas_feature0001_vector_view]

