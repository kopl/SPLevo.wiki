The Feature Outline provides a preview of a feature-based consolidation for a Variation Point Model. 

<a href="media/images/user/splevo-feature-outline.png"><img src="media/images/user/splevo-feature-outline.png"  alt="SPLevo Feature Outline"></a>

The term feature is aligned with common terminology in product-line engineering and describes a single element of program functionality that can be disabled or enabled independently. Typically the realization of a feature requires a set of changes (i.e. variant selections for respective variation points). 

In SPLevo features are the final result of refining the initial variation point model to a version were all variation points are merged and grouped in a way that they contribute self-contained, fully-functional feature realizations. 

The variation points and their groups can be renamed via the context menu. It is also possible to set a description for them, which is shown by hovering over the item.

The link button activates the synchronization with other views and editors such as the [[VPM Explorer]] or the [[Refinement Browser]]: After the selected element in another view changed, the corresponding element will be expanded in the Feature Outline.

The filter button enables the filter for variation points without assigned variability mechanism. This is useful if the [[auto-recommender|Variability Refactoring]] was unable to assign a mechanism to every variation point.

The variant button presents the variants available for each of the features. <br>

<a href="media/images/user/featureoutline-variants.png"><img src="media/images/user/featureoutline-variants.png"  alt="Feature Outline Variants"></a>