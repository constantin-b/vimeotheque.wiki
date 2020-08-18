# Vimeo API resources

All resources get added by using static method `\Vimeotheque\Vimeo_Api\Resource_Objects::register_resource( Resource_Interface )`

A `Resource_Interface` may extend `\Vimeotheque\Vimeo_Api\Resource_Abstract` and **must implement** `\Vimeotheque\Vimeo_Api\Resource_Interface`

## Resource registration

To register a resource, hook to action "init" and use the `\Vimeotheque\Vimeo_Api\Resource_Objects` singleton

`\Vimeotheque\Vimeo_Api\Resource_Objects::instance()->register_resource( new My_Resource() )`

## Defining a new resource

A new resource should extend `\Vimeotheque\Vimeo_Api\Resource_Abstract` for simplicity.

Resource constructor should set various parameters in abstract parent. Following example will use the [Vimeo Showcase](https://developer.vimeo.com/api/reference/showcases#get_showcase_videos) resource.

Note that in constructor you must load the default params, sort options, filtering options and resource name. Additional methods for retrieving the api endpoint ( `get_api_endpoint()` ) and labels can be defined. 

Resource implementation is done in conjunction with definition from Vimeo API; when defining default parameters, sorting options and filtering options you must consult the documentation for the exact names that must be used.

See [Showcase resource](https://github.com/constantin-b/codeflavors-vimeo-video-post-lite/blob/master/includes/libs/vimeo-api/album-resource.class.php) implementation for more details.

To flag a single entry resource (a resource that returns data for only one video), you must override abstract method `Resource_Abstract::is_single_entry()` in your concrete implementation (see the video thumbnails implementation: https://github.com/constantin-b/codeflavors-vimeo-video-post-lite/blob/master/includes/libs/vimeo-api/thumbnails-resource.class.php). 
