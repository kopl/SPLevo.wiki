## Resource Handling

Working with software implementations on a model level requires parsing the code and re-solving any references between the elements. Reference resolving has to been done accord-ing to the complex resolution logic of java. This is fully supported by JaMoPP, but requires a lot of processing resources. To improve the overall performance of the tooling, the resolved references are stored in a cache and transparently integrated in the EMF resources for reuse.

As shown in the figure below, the reference cache is filled during Extraction & Diffing and loaded during the later phases.<br>
<a href="media/images/development/JaMoPP-Cartridge-ResourceHandling.png"><img src="media/images/development/JaMoPP-Cartridge-ResourceHandling.png" width="100%" alt="New Consolidation Project"></a>

### Cache Concept
To fill the cache, the resolving is done by the standard `EcoreUtil#resolve()` method, but with the cache in between. The cache registers when a proxy URI of a resource is resolved, and tracks the proxy URI and the resolved target URI pointing to the referenced element.
In the cache, the paths to registered jar files are stored. This allows for reloading them when the persisted cache is loaded again. Resolved References are stored as mapping between proxy URI and resolved target URI. EMF stores the proxy-URIs of a resource in a unique order that does not change as long as the resource is not changed. Storing an ordered list of target URIs with the same order as the proxy URIs allows for replacing the proxy URIs with the previously cached target URIs. With the target URI in place, an absolute identifier exists to directly load the referenced model element without having to perform the complex resolving again.

### Extraction & Diffing
In this phase, jar and java files contained in the provided project paths are located and pro-cessed. First, the jar files are registered in the JavaClasspath of the ResourceSet and regis-tered in the ReferenceCache. Next, all java files are parsed and according JavaResources are registered in the ResourceSet. Next, the resolving is done for all resources, which triggers the filing of the ReferenceCache. When the resolving is done, the cache is persisted in the file system.
The difference analysis does not note the reference cache. It processes the already loaded ResourceSets only.
