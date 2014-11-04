## Architecture Overview
The component diagram below gives an overview of the component architecture for the KoPL tool chain. It is integrated into the IDE and consists of three basic building blocks:
* Components for Product-Line Consolidation
* Components for Product-Line Maintenance
* Components for Technology Cartridges (Potentially there can be various cartridges for different technology spaces. The architecture overview only contains the Technology Cartridge for Java that is required for the KoPL case studies.)

<a href="media/images/development/splevo-component-architecture.png"><img src="media/images/development/splevo-component-architecture.png" alt="SPLevo Component Archicture"></a>

Each of the main components consists' of one or more OSGi bundles published as features.

### Infrastructure Components

#### Releng Component
The Releng Component contains artifacts to automate the release process of the KoPL tool chain in terms of Continuous Delivery. These artifacts serve the following functions:
* Support for automated build using a Continuous Integration System ([Eclipse Buckminster](http://www.eclipse.org/buckminster/) / [Jenkins](http://jenkins-ci.org/))
* Configuration of coding conventions ([Checkstyle](http://eclipse-cs.sourceforge.net/) Profile)
* General utilities for testing
* Developer Documentation

#### Externals Component
The Externals Component wraps all 3rd Party libraries that are used in implementing the KoPL components in an OSGi bundle. This ensures a clear encapsulation of external dependencies. Since Externals is used by many SPLevo components its usage dependencies are not included in the dia-gram for the sake of readability.

### Components for Product-Consolidation

#### KoPL UI Component
The KoPL UI Component encapsulates all user interactions with the KoPL tool chain. It contributes
* **Editors** for users to enter data to configure the tool chain components or to communicate design decisions in the product-line consolidation process 
* **Wizards/Workflows** to guide users through steps of the consolidation process (to request the required configuration data or decisions in a guided way
* **Views** to allow for inspecting analysis results and the SPL design
The UI component does not contain any logic or functionally to actually implement the consolida-tion process. Instead, it uses services of components for the various steps of the consolidation process.

**Extension Points**    
The UI component exposes extension points that can be bound by service components 
* for contributing consolidation services and 
* for contributing technology specific visualizations. 
These UI extension points are used to call and parameterize all service components that implement functional requirements and require manual interaction. All other communication between tools is to be handled using component interfaces.

#### Extraction Component

The Extraction Component integrates technology-specific logic to derive a model from the input code for the product copies. It exposes its results as general [EMF Resources](http://en.wikipedia.org/wiki/Eclipse_Modeling_Framework), so technology-specifics are hidden to all components that call the extractors and components that are using extrac-tion results. 
**Input Data:** 
Software artifacts for product copies
**Output Data:**
EMF-based model for software artifacts
**Extension:**
Extensible with programming-language-specific extractors
