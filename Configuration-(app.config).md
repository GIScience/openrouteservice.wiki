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


## Routing settings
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


       


https://github.com/GIScience/openrouteservice/blob/1d2837a9d24cfad6840646069234f4f61c40bb57/openrouteservice/src/main/resources/app.config.sample