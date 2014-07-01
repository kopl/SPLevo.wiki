For the implementation of the graph-based variation point analysis, we make use of the open source GraphStream library http://graphstream-project.org/.

## Viewer with custom edge label

For the processing, we store the edge labels describing the relationships between variation point nodes as labels on the edges. 
These labels are strings stored as a list in a an attribute with the key `vp.relationship.label`.
To visualize a graph with labels build based on this custom attribute instead of the GraphStream's default attribute `ui.label`, 
a proxy class can be wrapped around the graph. We have implemented such a proxy in the class CustomEdgeLabelAttributeProxy.

To initialize a viewer with this proxy the following code can be used:

```java
  Viewer v = new Viewer(new CustomEdgeLabelAttributeProxy(graph, RelationshipEdge.RELATIONSHIP_LABEL));
  v.enableAutoLayout();
  v.addDefaultView(true);
  v.setCloseFramePolicy(CloseFramePolicy.HIDE_ONLY);
```

Further information can also be found at: http://www.bar54.de/blog/2012/12/graphstream-api-custom-label-attribute-proxy/

== Debug Visualisation ==
To get a fast visualisation of a current graph instance (e.g. for debugging), you just need to invoke

```java
graph.display();
```

on your graph instance g and it will open a swing window. Even inside your JUnit tests.
To prevent the viewer to be closed right away, you can append the following lines to send the main thread sleeping:
```java
  while (true) {
    Thread.sleep(2000);
  }
```