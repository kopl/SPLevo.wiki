After you finished [[Variability Analysis]] with one of the analyzers, you can investigate the found relationships in the refinement browser. 

The VPM Refinement Browser shows the merges and groupings of the variants and variation points that are based on the relationships identified with the used analyzer.
<a href="media/images/user/splevo-refinement-browser.png"><img src="media/images/user/splevo-refinement-browser.png" width="600"></a>

You can investigate each refinement by clicking on it. Then in the right part of the Refinement Browser, detailed information about the refinement is presented. In the center area, you can see a tree with variation points that will be merged or grouped with the selected refinement. To see the related code in the original resources, you can click on a variation point or a variant. The description of variation points, which might has been set in the [[VPM Explorer]] or the [[Feature Outline]] is shown by hovering over the item.

The Refinement Browser also shows a graph for the variation points and their relationships. This graph can be used to identify central variation points and relationship clusters. Here, a double click on a variation point node opens the according code locations. The graph is enabled by default but can be switched off by using the graph button in the upper right corner.

By using the context menu of an entry in the middle part, you can view the source locations in the usual source code editors or in a [[Unified Diff]] view. The name of the shown refinements can be adjusted by using the context menu in the left and center part of the Refinement Browser. After applying the refinements, the resulting groups and variation points are named as defined.

After investigating the refinements, you can accept them from the "play" icon in the top right corner of the Refinement Browser. The regular play icon applies all shown refinements. The play icon with the checkmark applies  only refinements selected in the most left part. Next, the refined Variation Point Model will be shown in the [[VPM Explorer]].
