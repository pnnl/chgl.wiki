# Using CHGL

Import CHGL into your project like such...

```chpl
use CHGL;
```

**Instantiating a Hypergraph**

```chpl
const numVertices = 1024;
const numEdges = 2048;
const distribution = new unmanaged Cyclic(startIdx=1);
var graph = new AdjListHyperGraph(numVertices, numEdges, distribution);
```

**Instantiating via a PropertyMap**

```chpl
type VertexProperty;
type EdgeProperty;
var pmap = new PropertyMap(VertexProperty, EdgeProperty);
const distribution = new unmanaged Block(...);
forall (x,y) in someData { 
   pmap.addVertexProperty(x);
   pmap.addEdgeProperty(y);
}
var graph = new AdjListHyperGraph(pmap, distribution);
```

**Inserting into Hypergraph**

```chpl
// Add edge from vertex with a property vp to an edge with a property ep
graph.addInclusion(vp, ep);
// Add edge from vertex with index vIx to an edge with index eIx
graph.addInclusion(vIx, eIx);
```