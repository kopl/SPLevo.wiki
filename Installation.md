## 2-Step Installation

SPLevo can be installed in two steps:

1. Install [Eclipse Kepler](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr2)   (Modelling Package recommended)
2. Install SPLevo through the [Eclipse Update Site Mechanism](http://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-124.htm)  
SPLevo Update Site: http://sdqweb.ipd.kit.edu/eclipse/splevo/nightly/

To get started with SPLevo you might want to check the [[Quick Start Guide]]

## Further Recommendation

As usual for Eclipse, you should raise the memory Eclipse is allowed to use. To do so, open the eclipse.ini files and configure the following settings (higher values are always welcom):
```
...
--launcher.XXMaxPermSize
256M
--launcher.XXMaxPermSize
256m
...
-Xms120m
-Xmx1024m
```