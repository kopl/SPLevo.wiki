#### Releng Component
The Releng Component contains artifacts to automate the release process of the KoPL tool chain in terms of Continuous Delivery. These artifacts serve the following functions:
* Support for automated build using a Continuous Integration System ([Eclipse Buckminster](http://www.eclipse.org/buckminster/) / [Jenkins](http://jenkins-ci.org/))
* Configuration of coding conventions ([Checkstyle](http://eclipse-cs.sourceforge.net/) Profile)
* General utilities for testing
* Developer Documentation

#### Externals Component
The Externals Component wraps all 3rd Party libraries that are used in implementing the KoPL components in an OSGi bundle. This ensures a clear encapsulation of external dependencies. Since Externals is used by many SPLevo components its usage dependencies are not included in the dia-gram for the sake of readability.