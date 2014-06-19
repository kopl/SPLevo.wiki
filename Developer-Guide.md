## Getting Started

To start developing for SPLevo, just follow these steps:

**0. Configure Git**  
If not yet done, we would recommend to configure your line end handling to prevent unnecessary changes to text files when working with git. Open a command line / shell and run
```git config --system core.autocrlf false```

**1. Install Eclipse Kepler Modelling SR2**  
http://eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr2

**2. Install Dependencies in Eclipse**  
Import the provided p2f file to trigger automatic installation of the required dependencies:
https://raw.githubusercontent.com/kopl/SPLevo/master/splevo-development-setup.p2f  
(_In Eclipse: Right Click -> Import -> Install -> Install Software Items from File_)

**3. Import the Source Code**  
Import Team ProjectSet from into your Eclipse Workspace:   
[Eclipse Team Project Set](https://raw.githubusercontent.com/kopl/SPLevo/master/splevo-eclipse-team-project-set.psf)  
(_In Eclipse: Right Click -> Import -> Team -> Team Project Set_)

**4. Recommended Development Tools (Optional)**

* EclEmma: http://update.eclemma.org/ (Test Code Coverage)
* JAutoDoc: http://jautodoc.sourceforge.net/update/ (Support for generating basic JavaDoc and code headers)
* Windowbuilder: Available from Kepler Update site
* Memory Analyzer (MAT): Available from Kepler Update site<br>https://www.eclipse.org/mat/
* JVM Monitor<br>Recommendable Profiler embedded in Eclipse<br>Project Website: http://jvmmonitor.org/