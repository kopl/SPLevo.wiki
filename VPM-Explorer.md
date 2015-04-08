The VPM Explorer allows to investigate all found variation points for a consolidation project.

After two product copies were analyzed for differences the corresponding [[variation point model]] (VPM) will be shown in the VP Explorer.<br>
<a href="media/images/user/splevo-vpexplorer.png"><img src="media/images/user/splevo-vpexplorer.png" width="300"></a>

The VPM lists all resources that differ between the product copies. For each difference in the respective resources a variation point is shown. For each variation point the variants are listed, that represent a specific implementation of the variation point for the respective product copy.

By using the context menu of an entry, you can view the source locations in the usual source code editors or in a [[Unified Diff]] view. The name and a description for the variation points can be set via the context menu as well. The description is shown by hovering over the item.

The undo button provides a drop down list containing all versions of the variation point model. By selecting a specific version, all later versions are deleted and the project is reverted to the selected version. This action has to be confirmed by the user.

The link button activates the synchronization with the [[Feature Outline]]: After the selected element in the [[Feature Outline]] changed, the corresponding element will be expanded in the VPM Explorer.