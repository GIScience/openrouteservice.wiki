# Introduction

Configuration of setting up your own **openrouteservice** instance is made with a app.config file formatted as JSON.
This config file controls which geographic area is covered, which services are enabled and for which routing profiles graphs will be built for.

# Settings
| key | type | description | example value |
|-----|------|-------------|-------|
|  ors   |  object | describes the top level element         |   {..}     |
|  ors.info  |  object | the topmost element to provide basic information about the service for signing and information purposes           |  {..}   |
|   ors.services            |  object |            |    {..}    |  
|   ors.services.routing            |  object |            |    {..}    | 
|   ors.services.routing            |  object |            |    {..}    |   
|   ors.services.routing.profiles |  object |            |    {..}    |  

## ors.info
| key | type | description | example value |
|-----|------|-------------|-------|
|  base_url  |  string |            |  "https://openrouteservice.org"   |
|  support_mail  |  string |         |  "support@openrouteservice.org"     |
|  author_tag  |  string |           |  "openrouteservice"    |
|  content_licence  |  string |           |  "LGPL 3.0"     |


### ors.services.routing
| key | type | description | example value |
|-----|------|-------------|-------|      
|   enabled  |   boolean       |   Enables or disables (true/false) the end-point. Default value is true.    | true |
|   mode  |   string       |   Can be either "normal" or "preparation". If "preparation" then graphs will be built and the service will be shut down afterwards.    | "normal"  |
|   description  |   string       |      | "This is a routing file from openrouteservice" |
|   name  |   string       |      | "openrouteservice routing" |
|   sources  |   list       |      | ["heidelberg.osm.gz"] |
|   init_threads  |    number     |  The number of threads used to initialize (build/load) graphs. Higher numbers requires more RAM.   | 2 |
|   attribution  |    string     |     | "openrouteservice.org, OpenStreetMap contributors" |


#### ors.services.routing.profiles
| key | type | description | example value |
|-----|------|-------------|-------|      
|   active    |  list | Defines a list of active routing profiles. The element name XXX must correspond to a notation "profile-XXX", which is used in the following sections. Can be one or many of "car", "hgv", "bike-regular", "bike-mountain", "bike-road", "bike-electric", "walking", "hiking", "wheelchair"      |    ["car", "bike-regular"]  |
|   default_params    |  object |  Set parameters that is applied to every profile by default.     |    {...}  |

##### ors.services.routing.profiles.default_params
| key | type | description | example value |
|-----|------|-------------|-------| 
|   encoder_flags_size    |  number |  The number of bytes used for FlagEncoders    |   8  |
|   graphs_root_path    |  string |  The root path to a directory for storing graphs    |   "../graphs"  |
|   elevation_provider    |  string | The name of an elevation provider. Possible values are multi, cgiar or srtm    |   "multi"  |
|   elevation_cache_path    |  string | The path to a directory in which SRTM tiles will be stored    |   "elevation_cache"  |
|   elevation_cache_clear    |  boolean | keep elevation data once it has been downloaded    |   false  |
|   instructions    |  boolean | Specifies whether way names will be stored during the import or not    |   true  |
|   maximum_distance    |  number | The maximum allowed total distance of a route    |   100000  |
|   maximum_segment_distance_with_dynamic_weights    |  number | The maximum allowed distance between two way points when dynamic weights are used    |   50000  |
|   maximum_waypoints   |  number | The maximum number of way points in a request    |   50  |
|   preparation    |  object |  ...    |    {...}  |

###### ors.services.routing.profiles.default_params.preparation
| key | type | description | example value |
|-----|------|-------------|-------| 
|   min_network_size    |  number |      |   200  |
|   min_one_way_network_size    |  number |      |   200  |
|   methods    |  object |      |   {...}  |     
              
####### ors.services.routing.profiles.default_params.preparation.methods
| key | type | description | example value |
|-----|------|-------------|-------| 
|   min_network_size    |  number |      |   200  |
|   min_one_way_network_size    |  number |      |   200  |
|   methods                    |  object |      |   {..} |

####### ors.services.routing.profiles.default_params.preparation.methods.ch

| key | type | description | example value |
|-----|------|-------------|-------| 
|   enabled    |  boolean |      |   true  |
|   threads    |  number |      |   1  |
|   weightings  |  string |      |  "fastest" |

####### ors.services.routing.profiles.default_params.preparation.methods.lm

| key | type | description | example value |
|-----|------|-------------|-------| 
|   enabled    |  boolean |      |   true  |
|   threads    |  number |      |   1  |
|   weightings  |  string |      |  "fastest|shortest" |
|   landmarks  |  number |      |  16 |

###### ors.services.routing.profiles.default_params.execution
| key | type | description | example value |
|-----|------|-------------|-------| 
|   min_network_size    |  number |      |   200  |
|   min_one_way_network_size    |  number |      |   200  |
|   methods    |  object |      |   {...}  |

      preparation: {
                min_network_size: 200,
                min_one_way_network_size: 200,

                methods: {
                 
                  lm: {
                    enabled: true,
                    threads: 1,
                    weightings: "fastest|shortest",
                    landmarks: 16
                  }
                }
              }
              execution: {
                methods: {
                  # Contraction hierachies
                  ch: {
                    disabling_allowed: true
                  },
                  # Landmarks
                  lm: {
                    disabling_allowed: true,
                    active_landmarks: 8
                  }
                }
              }  


          


       


https://github.com/GIScience/openrouteservice/blob/1d2837a9d24cfad6840646069234f4f61c40bb57/openrouteservice/src/main/resources/app.config.sample