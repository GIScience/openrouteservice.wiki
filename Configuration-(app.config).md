# Introduction

Configuration of setting up your own **openrouteservice** instance is made with a app.config file formatted as JSON.
This config file controls which geographic area is covered, which services are enabled and for which routing profiles graphs will be built for.

# Settings

| key | type | description | value |
|-----|------|-------------|-------|
|  ors   |  object | describes the top level element         |        |
|  ors.info  |  object | the topmost element to provide basic information about the service for signing and information purposes           |  base_url: "https://openrouteservice.org/",<br>support_mail:"support@openrouteservice.org",<br>author_tag: "openrouteservice",<br>content_licence: "LGPL 3.0"      |
|  ors.info  |  object | the topmost element to provide basic information about the service for signing and information purposes           |     |
|  ors.info.base_url  |  string |            |  https://openrouteservice.org   |
|  ors.info.support_mail  |  string |         |  support@openrouteservice.org     |
|  ors.info.author_tag  |  string |           |  openrouteservice    |
|  ors.info.content_licence  |  string |           |  LGPL 3.0     |
|   ors.services |  object |        |         |
|   ors.services.routing  |  object |         |         |
|   ors.services.routing.enabled  |   boolean       |   Enables or disables (true/false) the end-point. Default value is true.    | true (false) |
|   ors.services.routing.mode  |   string       |   Can be either "normal" or "preparation". If "preparation" then graphs will be built and the service will be shut down afterwards.    | normal  |

# Enables or disables (true/false) the end-point. Default value is true.
        enabled: true,
        mode: "normal",
        # routing_description and routing_name provide basic information to sign and name routing exports
        routing_description: "This is a routing file from openrouteservice",
        routing_name: "openrouteservice routing",
        # The path to an OpenStreetMap data file.
        sources: ["openrouteservice/src/main/files/heidelberg.osm.gz"],
        # The number of threads used to initialize (build/load) graphs. Higher numbers requires more RAM.
        init_threads: 2,
        attribution: "openrouteservice.org, OpenStreetMap contributors",
        # Defines a set of routing profiles.


https://github.com/GIScience/openrouteservice/blob/1d2837a9d24cfad6840646069234f4f61c40bb57/openrouteservice/src/main/resources/app.config.sample