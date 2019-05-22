One of the common themes in plugin development is to need to get result view of the target entity as will be after the plugin has been finished.  Since by default, the target contains only the information that is included in the update request, this information will need to be [coalesced](https://en.wikipedia.org/wiki/Null_coalescing_operator) with an image.  So basically, combine all of the attributes of the target entity from the database, that I've specified in the pre/post image registration, with the pipeline target itself.  The [extension class in the DLaB.Xrm namespace](https://github.com/daryllabar/DLaB.Xrm/blob/a88fefadb0539e44daad97ad914e024ea720caea/DLaB.Xrm.Workflow/App_Packages/DLaB.Xrm.Source.2.3.0.3/Plugin/Extensions.cs#L279) adds an extension method to the [IPluginExecutionContext](https://docs.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.ipluginexecutioncontext) interface to simplify this:

``` C#
using Source.DLaB.Xrm;

...

var currentImage = context.CoalesceTargetWithPreEntity<Contact>();
var firstName = entity.FirstName; // This will be either the first name from the target if it exists, or the first name from the pre-Image
```

Just be aware the `currentImage` variable in the example above is not the actual target, and updating it's attributes will not directly affect the plugin pipeline and be updated in the database (as is the case for the target in Pre Operation Plugins).
     
