The VPM Explorer allows to investigate all found variation points for a consolidation project.

Initially, the VPM Explorer is empty. It is filled as soon as a [[variation point model]] (VPM) is loaded either via the VPM loading button in the SPLevo Dashboard or by refining an existing VPM. Additionally it is possible to select a VPM to be loaded directly in the VPM Explorer. You can select the latest VPMs of all open consolidation projects in your workspace (as shown in the figure below).<br>
<a href="media/images/user/splevo-vpexplorer.png"><img src="media/images/user/splevo-vpexplorer-empty.png" width="300"></a>

After two product copies were analyzed for differences the corresponding [[variation point model]] (VPM) will be shown in the VP Explorer.<br>
<a href="media/images/user/splevo-vpexplorer.png"><img src="media/images/user/splevo-vpexplorer.png" width="300"></a>

The VPM lists all resources that differ between the product copies. For each difference in the respective resources a variation point is shown. For each variation point the variants are listed, that represent a specific implementation of the variation point for the respective product copy.

By using the context menu of an entry, you can view the source locations in the usual source code editors or in a [[Unified Diff]] view. The name and a description for the variation points can be set via the context menu as well. The description is shown by hovering over the item.

The undo button provides a drop down list containing all versions of the variation point model. By selecting a specific version, all later versions are deleted and the project is reverted to the selected version. This action has to be confirmed by the user.

The link button activates the synchronization with other views and editors such as the [[Feature Outline]] or the [[Refinement Browser]]: After the selected element in another view changed, the corresponding element will be expanded in the VPM Explorer.