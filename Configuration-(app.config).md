# Introduction

Configuration of setting up your own **openrouteservice** instance is made with a app.config file formatted as JSON.
This config file controls which geographic area is covered, which services are enabled and for which routing profiles graphs will be built for.

# Settings
| key | type | description | example value |
|-----|------|-------------|-------|
|  ors   |  object | describes the top level element         |   {..}     |
|  ors.info  |  object | the topmost element to provide basic information about the service for signing and information purposes           |  {..}   |
|   ors.services            |  object |            |    {..}    |  

## Information settings
| key | type | description | example value |
|-----|------|-------------|-------|
|  ors.info.base_url  |  string |            |  "https://openrouteservice.org"   |
|  ors.info.support_mail  |  string |         |  "support@openrouteservice.org"     |
|  ors.info.author_tag  |  string |           |  "openrouteservice"    |
|  ors.info.content_licence  |  string |           |  "LGPL 3.0"     |


## Routing general settings
| key | type | description | example value |
|-----|------|-------------|-------|      
|   ors.services.routing    |  object |             |     {..}   |
|   ors.services.routing.enabled  |   boolean       |   Enables or disables (true/false) the end-point. Default value is true.    | true |
|   ors.services.routing.mode  |   string       |   Can be either "normal" or "preparation". If "preparation" then graphs will be built and the service will be shut down afterwards.    | "normal"  |
|   ors.services.routing.description  |   string       |      | "This is a routing file from openrouteservice" |
|   ors.services.routing.name  |   string       |      | "openrouteservice routing" |
|   ors.services.routing.sources  |   list       |      | ["heidelberg.osm.gz"] |
|   ors.services.routing.init_threads  |    number     |  The number of threads used to initialize (build/load) graphs. Higher numbers requires more RAM.   | 2 |
|   ors.services.routing.attribution  |    string     |     | "openrouteservice.org, OpenStreetMap contributors" |


## Routing profile settings
| key | type | description | example value |
|-----|------|-------------|-------|      
|   ors.services.routing<br>.profiles    |  object |             |     {..}   |
|   ors.services.routing<br>.active    |  list | Defines a list of active routing profiles. The element name XXX must correspond to a notation "profile-XXX", which is used in the following sections. Can be one or many of "car", "hgv", "bike-regular", "bike-mountain", "bike-road", "bike-electric", "walking", "hiking", "wheelchair"      |    ["car", "bike-regular"]  |
|   ors.services.routing<br>.default_params    |  object |  Set parameters that is applied to every profile by default.     |    {...}  |
|   ors.services.routing<br>.default_params.encoder_flags_size    |  number |  The number of bytes used for FlagEncoders    |   8  |
|   ors.services.routing<br>.default_params.graphs_root_path    |  string |  The root path to a directory for storing graphs    |   "../graphs"  |
|   ors.services.routing<br>.default_params.elevation_provider    |  string | The name of an elevation provider. Possible values are multi, cgiar or srtm    |   "multi"  |
|   ors.services.routing<br>.default_params.elevation_cache_path    |  string | The path to a directory in which SRTM tiles will be stored    |   "elevation_cache"  |
|   ors.services.routing<br>.default_params.elevation_cache_clear    |  boolean | keep elevation data once it has been downloaded    |   false  |
|   ors.services.routing<br>.default_params.instructions    |  boolean | Specifies whether way names will be stored during the import or not    |   true  |
|   ors.services.routing<br>.default_params.maximum_distance    |  number | The maximum allowed total distance of a route    |   100000  |
|   ors.services.routing<br>.default_params<br>.maximum_segment_distance_with_dynamic_weights    |  number | The maximum allowed distance between two way points when dynamic weights are used    |   50000  |
|   ors.services.routing<br>.default_params<br>.maximum_waypoints   |  number | The maximum number of way points in a request    |   50  |
|   ors.services.routing<br>.default_params<br>.maximum_waypoints   |  number | The maximum number of way points in a request    |   50  |




            # The parameters for the pre-processing stage.
            preparation: {
              min_network_size: 200,
              min_one_way_network_size: 200,

              methods: {
                # Landmarks
                lm: {
                  # Enables or disables landmarks features.
                  enabled: true,
                  # The number of threads used to compute landmarks.
                  threads: 1,
                  # A pipe (|) separated list of weightings used for Landmarks.
                  weightings: "fastest|shortest",
                  # The number of landmarks.
                  landmarks: 16
                }
              }
            }
            # The parameters for the execution stage.
            execution: {
              methods: {
                lm: {
                  disabling_allowed: true,
                  active_landmarks: 8
                }
              }
            }
          },



       


https://github.com/GIScience/openrouteservice/blob/1d2837a9d24cfad6840646069234f4f61c40bb57/openrouteservice/src/main/resources/app.config.sample