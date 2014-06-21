The SPLevo Differnece Analysis identifies the differences between the extracted software models.<br>
It produces a difference model specific to source code changes, implemented based on the Eclipse EMF Compare infrastructure.

## Diffing Strategy

The diffing makes use of typical model differencing phases specified by Xing et al.. They have proposed to use:  
* '''MatchingPhase''' to find corresponding elements in the compared models
* '''DiffingPhase''' to find differences (attributes, references, etc.) in the corresponding or unmached elements
* '''Postprocessor''' model clean up etc.

### False Positives vs. False Negatives

* **False Positives**  
A difference is detected that can be ignored
* **False Negative**  
A difference has been filtered but actually is relevant

**General rule:** False positives are better than false negatives.<br>
The latter carries the risk of invalid differences and downstream consolidation processes. This must be prevented.
False positives potentially lead to more review effort for the product line engineer which reduces the advantage of the approach.
However, this is more acceptable compared to invalid results.

### Nested Diffs
The difference analysis will not return any nested diffs.

For example, the following code variants:
```java
try{
  return "hello";
} catch (Exception iea){
  return "iea";
}
```
and
```java
try{
  return "hello";
} catch (RuntimeException e){
  return "e";
}
```
Will result in a single change for the catch block. The nested change of the return statement will not be registered separately.
This is done to work with plain variation points later on.

If nested changes exist, the place to handle this is the postDiff() hook method of the EMFCompare IPostProcessor interface.
For example, in the JaMoPP Cartridge, the class is named <tt>JaMoPPPostProcessor</tt>

## Similarity Decisions (General)
More information about model / technology specific similarity decisions can be found in the according technology cartridges.

### if-Statements
If and else if statements are treated to be similar if they are at the same code location (container) and have the same condition (expressions).

### Variable Declarations
Variables are treated as similar if their name and location is similar.
The variable type is not considered as it is treated as a degree of freedom.
The following statements are matched but handled as modified:
```java
  String var1 = new String();
```

```java
  Object var1 = new String();
```

## Diffing JaMoPP Cartridge

### Configuration

### Resources
The JaMoPP extractor loads all Java files contained the selected project directories. It also registers all contained jar archives in it's class path for reference resolving.

During the difference analysis, the JaMoPP scope filter excludes classifier registered in the classpath only (i.e. identified by URI starting with pathmap:/javaclass/. These are typically external libraries or java runtime libraries not available as source code. Hence not reasoanble to diff as part of code consolidation.

In addition, a configuration option is available to exclude specific files based on their file name (e.g. <tt>package-info.java</tt>).


### Classifier Normalization
Option key for classifier normalization.  
The purpose of this option is to normalize the classifier of the integration variant.
This is applied to the Classifier Software Element as well as to the Java source file names.

**Example:**  
If the original code contains a classifier named:
`MyClass`
and the customized code contains a classifier named:
`MyClassCust`
the normalization pattern can be used to remove the suffix from the classifier. 

One rule is specified per line.<br>
Each line specifies a prefix or suffix to replace.
The arbitrary part of the classifiers name to keep is identified with an astrix '*'. 

**Examples:**  
To remove the suffix "Custom" from the name "MyClassCustom" the pattern must be specified as "*Custom".<br>
To remove the prefix "My" from the name "MyBaseClass" the pattern must be specified as "My*".

## References / Further Reading

* [Z. Xing and E. Stroulia. "UMLDiff: an algorithm for object-oriented design differencing". In Proceedings of the 20th IEEE/ACM international Conference on Automated software engineering, pages 54-65. ACM, 2005.](http://dl.acm.org/citation.cfm?id=1101919)