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

### VPM Initialization
The VPM is initialized from the differences detected before. As the caches are already in place and loaded by the difference analysis, no explicit treatment is required.
If the VPM is created in memory, the [VPMUtil class](https://github.com/kopl/SPLevo/blob/master/VPM/org.splevo.vpm/src/org/splevo/vpm/VPMUtil.java) provides a save method to store the model in the file system.

### VPM Analysis (and further processing)
To work with an existing varation point model, the [VPMUtil class](https://github.com/kopl/SPLevo/blob/master/VPM/org.splevo.vpm/src/org/splevo/vpm/VPMUtil.java) provides support for loading the model while ensuring the required EMF meta models are registered before.

The load method accepts a prepared ResourceSet. This allows for registering the according cache files to improve the on demand resolving of references.

The following code snippet illustrates how the extraction service can be used to prepare a ResourceSet. In the background, all registered technology specific extraction services are contacted to improve 

```java
/* *** Prepare ResourceSet *** */
ResourceSetImpl resourceSet = new ResourceSetImpl();

List<String> sourceModelPaths = Lists.newArrayList();
sourceModelPaths.add(splevoProject.getSourceModelPathLeading());
sourceModelPaths.add(splevoProject.getSourceModelPathIntegration());

DefaultExtractionService extractionService = new DefaultExtractionService();
extractionService.prepareResourceSet(resourceSet, sourceModelPaths);

/* *** Load Model *** */
File vpmFile = new File("my/model/path/MyModel.vpm");
VariationPointModel vpm = VPMUtil.loadVariationPointModel(vpmFile, resourceSet);
```

### Components

#### JaMoPP Extractor Component
The JaMoPP Extractor Component contributes an extension to extract EMF-based JaMoPP models from Java code.

**Implementation**

The implementation of the JaMoPP Extractor Component is part of the JaMoPP technology cartridge. The implementation can be found at: [JaMoPP Technology Cartridge](https://github.com/kopl/SPLevo/tree/master/JaMoPPCartridge)

#### JaMoPP Merge Decider Component
The JaMoPP Merge Decider Component contributes an extension to identify variation points in Ja-MoPP Java models, which can be merged with each other.


**Implementation**

The implementation of the JaMoPP Merge Decider Component is part of the JaMoPP technology cartridge. The implementation can be found at: [JaMoPP Technology Cartridge](https://github.com/kopl/SPLevo/tree/master/JaMoPPCartridge)


#### JaMoPP Dependency Analyzer Component
The JaMoPP Dependency Analyzer Component contributes an extension to determine dependencies in JaMoPP Java models.


**Implementation**

The implementation of theJaMoPP Dependency Analyzer Component is part of the JaMoPP technology cartridge. The implementation can be found at: [JaMoPP Technology Cartridge](https://github.com/kopl/SPLevo/tree/master/JaMoPPCartridge)


#### JaMoPP Semantic Content Provider Component
The JaMoPP Semantics Content Provider Component contributes an extension to extract terms from software elements to be processed by the technology independent semantic analyzer.


**Implementation**

The implementation of the JaMoPP Semantic Content Provider Component is part of the JaMoPP technology cartridge. The implementation can be found at: [JaMoPP Technology Cartridge](https://github.com/kopl/SPLevo/tree/master/JaMoPPCartridge)


#### JaMoPP Refactoring Component
The JaMoPP Refactoring Component contributes extensions to refactor JaMoPP Java models for introducing variability mechanisms during product-line consolidation.


**Implementation**

The implementation of the JaMoPP Refactoring Component is part of the JaMoPP technology cartridge. The implementation can be found at: [JaMoPP Technology Cartridge](https://github.com/kopl/SPLevo/tree/master/JaMoPPCartridge)


#### JaMoPP Java Model Component
The JaMoPP Java Model Component contributes an EMF-based model for representing Java programs. Using wrappers it is integrated into the VPM for generically representing Java software artifacts.


**Implementation**

The implementation of the JaMoPP Model Component is part of the JaMoPP tool. The implementation can be installed from: [JaMoPP Update Site](http://jamopp.org/update_trunk)


#### JaMoPP Java Editor Component
The JaMoPP Java Editor component contributes an editor for displaying and highlighting Java pro-grams with respect to variability mapping and implementation.

The implementation of the JaMoPP Java Editor Components is part of the JaMoPP tool. The implementation can be installed from: [JaMoPP Update Site](http://jamopp.org/update_trunk)