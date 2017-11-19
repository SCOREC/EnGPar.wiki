## Contents
[Building and Installing](https://github.com/SCOREC/EnGPar/wiki/Getting-Started-with-EnGPar-Load-Balancing#building-and-installing)

[Initialization and Finalization](https://github.com/SCOREC/EnGPar/wiki/Getting-Started-with-EnGPar-Load-Balancing#initialization-and-finalization)

[Construct the N-Graph](https://github.com/SCOREC/EnGPar/wiki/Getting-Started-with-EnGPar-Load-Balancing#construct-the-n-graph)

[Load Balancing](https://github.com/SCOREC/EnGPar/wiki/Getting-Started-with-EnGPar-Load-Balancing#load-balancing)

[Retrieving the Partition](https://github.com/SCOREC/EnGPar/wiki/Getting-Started-with-EnGPar-Load-Balancing#retrieving-the-partition)

[Examples](https://github.com/SCOREC/EnGPar/wiki/Getting-Started-with-EnGPar-Load-Balancing#examples)

## Building and Installing

See README.md in the top level directory of the repo.

## Initialization and Finalization
The first two calls required to use EnGPar are an initialize routine and a
finalize routine:
```
  // C++
  EnGPar_Initialize()
  EnGPar_Finalize()
  // FORTRAN
  call cengpar_initialize()
  call cengpar_finalize()
```
These two functions must be run in between the `MPI_Init` and `MPI_Finalize`
calls and any further APIs used from EnGPar must be contained within these two
calls. <br />

If the target application uses a communicator outside of `MPI_COMM_WORLD`, one can
call the following to switch all communicators used in EnGPar to the one given:
```
  // C++
  PCU_Switch_Comm(communicator)
  // FORTRAN
  call cengpar_setftncommunicator(communicator)
```

## Construct the N-Graph
There are four functions required to construct an N-Graph. The first is a call
to create an empty graph:
```
  // C++
  agi::Ngraph* g = createEmptyGraph();
  // FORTRAN
  type(c_ptr) :: graph
  graph = cengpar_createEmptyGraph()
```

For the remaining three steps vectors must be filled with the appropriate data
and passed into the N-graph to construct each part of the graph.

### Constructing the vertices
The first set of data sets up the vertices and sets the type of edges to either
traditional or hyperedges.  The function looks like the following:

```
  // C++
  void constructVerts(bool isHG,
                      std::vector<gid_t>& verts,
                      std::vector<wgt_t>& weights)
  // FORTRAN
  call cengpar_constructVerts(graph, isHG, verts, weights, nverts)
```

The `isHG` input argument indicates if the graph uses hyperedges (`true` or `1`)
or not (`false` or `0`). The `verts` argument is a list of globally unique ids
for the vertices of the graph owned by the process. The `weights` argument is a
list of weights of each vertex. If this list is provided as empty the weights
will be uniformly assigned to 1.  In the FORTRAN interface function `nverts`
specifies the number of entries in the `verts` and `weights` lists, and `graph`
is the opaque pointer to the Ngraph structure.

### Constructing the edges
The next set of data creates the adjacencies between the vertices just
constructed. This data is provided with the following function:
```
  // C++
  etype constructEdges(std::vector<gid_t>& edge_ids,
                       std::vector<lid_t>& degs,
                       std::vector<gid_t>& pins,
                       std::vector<wgt_t>& weights);
  // FORTRAN
  call cengpar_constructEdges(graph, edge_ids, degs, weights, pins, nedges, npins)
```
The argument `edge_ids` is similar to the vertex array in the previous call; it
provides a list of global edge ids. Unlike vertices though, a given edge id may appear
on multiple processes if it is cut by the part boundary (i.e, it spans two or more parts).
The argument `degs` is a list defining how many vertices (both, on- and
off-process) are incident to each edge.
For a traditional graph the degree of each edge will be two. The degree of
hyperedges is application dependant. The `pins` argument is the list of vertex
global ids incident to each (hyper)edge.  The length of the `pins` list should
be equal to the sum of degrees in the `degs` list.

If there is more than one type of adjacency between the vertices, then multiple
edge types can be constructed by calling the `constructEdges` function once for
each type of adjacency.  The value returned by the function is
an identifier for the edge type constructed and can be used to access that type
of edge in the APIs for the N-Graph.

### Constructing the layer of ghosts
The final set of data to set up is the layer of ghost vertices required by the
N-Graph. Specifically, for every vertex in the list of `pins` that is not locally
owned the remote owner of that vertex is required.
```
  // C++
  void constructGhosts(std::unordered_map<gid_t, part_t>& owns);
  // FORTRAN
  call cengpar_constructGhosts(graph, ghostverts, ghostowners, nghosts)
```
In the C++ interface the association of a ghost vertex global id with the owner part is
is defined by the `owns` map.  In the FORTRAN interface two lists, `ghostverts`
and `ghostowners` of length `nghosts` define the association.

Once the graph has been constructed you can verify that the adjacency is correct
by running the following function:
```
  // C++
  agi::checkValidity(g);
  // FORTRAN
  call cengpar_checkValidity(graph);
```

Finally, after everything that is needed with the N-Graph is completed, the
following function should be called to destroy the graph and clean up all its
memory.
```
  // C++
  agi::destroyGraph(g)
  // FORTRAN
  call cengpar_destroyGraph(graph);
```

## Load Balancing
The general way to run EnGPar's load balancing procedures is in the following
form:
```
  // C++
  agi::Balancer* balancer = engpar::callToBalancer(...)
  balancer->balance(tolerance)
```

If the goal is to balance out the vertices of the graph one can use the
following function to construct a balancer that does so:
```
  agi::Balancer* engpar::makeVtxBalancer(agi::Ngraph* g,
                                         double stepFactor=0.1,
                                         int verbosity=0);
```
The first argument, `g`, is the graph. The second, `stepFactor`, controls how much
weight can be sent in a single iteration, and the final, `verbosity`, is the level
of output provided by EnGPar; the higher the value the more output.  Note that
higher levels of verbosity can increase computation and communication costs.

To have more control over how EnGPar balances the graph a general balancer can
be constructed with the following calls:
```
 engpar::Input* input = new engpar::Input(g);
 ai::Balancer balancer = makeBalancer(input,verbosity);
```

Various control mechanisms can be set in the input object in order to control
many aspects of how EnGPar works. See the header `partition/engpar_input.h` for more
information.

When using the FORTRAN interface, graph vertices can be balanced with the
following call:
```
  // FORTRAN
  call cengpar_balanceVertices(graph, tol, stepfactor, verbosity);
```

## Retrieving the partition
After balancing the graph the resulting assignment of graph vertices to
processors can be retrieved using the following call:
```
  // C++
  agi::PartitionMap* map = g->getPartition();
```
In C++, the returned `PartitionMap` maps from the vertex global ids to
the communicator rank that they should be assigned.
Every vertex that originally belonged on a part before partitioning will have an
entry in the map.

The `PartitionMap` structure supports two methods of access. The first provides an
iterator to access the pairs of vertex global id to part info.  This works well for
application data that supports random access via global id.
```
  agi::PartitionMap::iterator itr;
  for (itr=map->begin();itr!=map->end();itr++) {
    agi::gid_t gid = itr->first;
    int new_owner = itr->second;
    ...
  }
```

The second method supports random access to the part assignment given the global
id.
```
  for(each data representing Ngraph vertices) {
    //get gid of the data entry
    int new_owner = map->at(data);
    ...
  }
```

In FORTRAN,
```
  // FORTRAN
  call cengpar_getPartition(graph, verts, parts, nverts)
```
returns the list of global vertex ids, `verts`, and their new process assignment, `parts`.

## Examples

### Vertex based partition of a mixed mesh

[<img src="https://github.com/SCOREC/EnGPar/wiki/meshToHypergraph.png">](https://github.com/SCOREC/EnGPar/wiki/meshToHypergraph.png)


The figure above depicts a mixed mesh on two processes with a vertex-based
partition.
There are six mesh elements labelled `a` through `f`.
Five of the elements are triangles and one is a quadrilateral.
The eight mesh vertices are labelled `0` through `7`.
Mesh edges are not labelled.

The mesh elements on each part are defined by the locally owned vertices, and
the elements they are adjacent to.
Vertices `0`, `1`, and `2` are owned by part 0, `P0`.  The remaining vertices
are owned by part 1, `P1`.
Due to this assignment of vertices, elements `c`, `b`, and `d` span the part
boundary between `P0` and `P1` and exist on both parts.


The lists shown to the right of the figure define the information needed to
create an Ngraph with hyperedges from this partitioned mesh.
For each mesh vertex a graph vertex is created.
Likewise, for each mesh element a hyperedge is created.

Locally owned mesh vertices, and their weights, are defined by the `vertices`
and `vtxWeights` lists.
For this example we assume that the graph vertices are uniformly weighted.
Next, the  hyperedges, and their weights, are created via the `edges` and
`edgeWeights` lists.
In the figure a hyperedge is marked with a square.
Note that the elements spanning the part boundary (`c`,`b`, and `d`) exist in
the `edges` list of both `P0` and `P1`.
The weights associated with each type of element are symbolically denoted as `t`
and `q`, respectively.

Additional information is needed to complete the definition of hyperedges from
mesh elements and the vertices on their closure.
First, the number of vertices on the closure of each element defines the degree
of the hyperedges; i.e., degree(triangle)=3 and degree(quad)=4.
Next, the list of vertices on the closure are listed in `pins`.
In the figure a pin is depicted as an hashed edge between a hyperedge and a vertex.
Finally, each non-local vertex that exists in the `pins` list is placed in the
`ghostVertices` list along with its corresponding remote process id in the
`ghostOwners` list.
