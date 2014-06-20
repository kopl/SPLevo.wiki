You want to start developing for or with SPLevo? Do not miss our [[Getting Started Guide|Developer-Guide#getting-started]] below.  
We appriciate any contributions to documentation, code, or ideas. Feel free to fork, send pull requests, or send us a message. 

We provide further topics about using SPLevo and the software itself. The best page to enter the user documentation area is the wiki's [[Home]].  
To learn more about the software and developing for or with it, you can choose from the sections below:
* [[Recommended Tools|Development/Recommended Tools]]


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

**What's next?**

* Be sure you to make yourself familar with out [[Coding Conventions|Development/Coding Conventions]]
* Checkout our [[recommended development tools|Development/Recommended Tools]]