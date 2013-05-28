This is the ublas distributed project for GSOC 2013. 

Planned interface:
---
```c++

using   std::make_shared;
using   namespace boost;
using   namespace boost::numeric;
```

If using more than one controllers:
```c++
// Setup the mpi environmnet and a comminucator
auto    env =   make_shared<mpi::environment>( argc, argv );
auto    world = make_shared< mpi::communicator >( );

// Setup an ublas::distriburted controller
auto  cntrl =   make_shared<ublas::distributed::controller>( env, world ); 
```

If using only one controller:
```c++
auto  cntrl = make_shared<ublas::distributed::controller>(); 
```

Basic example:
```c++
ublas::distributed::vector<double>  a( cntrl, 20000 ), b( cntrl, 20000 ), c( cntrl, 20000 );

for (auto i = 0; i !=a.local_size(); i++) 
    b[i] = 2 * b.global(i) ; // operator[] fetches only local elements

for (auto i = 0; i !=a.local_size(); i++) 
    c[i] = 3 * c.global(i) ; // global(i) returns the global index of the local index i

a = 2 * b + 4 * c; // This will execute immediately on all processors. 
```