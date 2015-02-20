#### Releng Component
The Releng Component contains artifacts to automate the release process of the KoPL tool chain in terms of Continuous Delivery. These artifacts serve the following functions:
* Support for automated build using a Continuous Integration System ([Eclipse Buckminster](http://www.eclipse.org/buckminster/) / [Jenkins](http://jenkins-ci.org/))
* Configuration of coding conventions ([Checkstyle](http://eclipse-cs.sourceforge.net/) Profile)
* General utilities for testing
* Developer Documentation

**Implementation**

The implementation of all Releng Components can be found at: [Releng Components](https://github.com/kopl/SPLevo/tree/master/Releng). It consists of the following components:
* [org.splevo.docs](https://github.com/kopl/SPLevo/tree/master/Releng/org.splevo.docs) - SPLEvo Developer Documentation
* [org.splevo.releng.buckminster](https://github.com/kopl/SPLevo/tree/master/Releng/org.splevo.releng.buckminster) - SPLEvo Build Automation
* [org.splevo.releng.codeconventions](https://github.com/kopl/SPLevo/tree/master/Releng/org.splevo.releng.codeconventions) - SPLEvo coding conventions
* [org.splevo.tests](https://github.com/kopl/SPLevo/tree/master/Releng/org.splevo.tests) - SPLEvo testing utils

#### Externals Component
The Externals Component wraps all 3rd Party libraries that are used in implementing the KoPL components in an OSGi bundle. This ensures a clear encapsulation of external dependencies. Since Externals is used by many SPLevo components its usage dependencies are not included in the diagram for the sake of readability.


**Implementation**

The implementation of all External Components can be found at: [External Components](https://github.com/kopl/SPLevo/tree/master/External)
