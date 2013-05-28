This is the ublas distributed project for GSOC 2013. 

Planned interface:
---
```C++
Conceptual ublas::distributed interace:
// =============================================================
using   std::make_shared;
using   namespace boost;
using   namespace boost::numeric;

// INITIALIZATION (if you plan to use more than one controllers)
// -------------------------------------------------------------


// Setup the mpi environmnet and a comminucator
auto    env =   make_shared<mpi::environment>( argc, argv );
auto    world = make_shared< mpi::communicator >( );

// Setup an ublas::distriburted controller
auto  cntrl =   make_shared<ublas::distributed::controller>( env, world ); 
```