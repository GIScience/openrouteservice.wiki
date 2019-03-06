# Introduction

Configuration of setting up your own **openrouteservice** instance is made with a app.config file formatted as JSON.
This config file controls which geographic area is covered, which services are enabled and for which routing profiles graphs will be built for.

# Settings

| key | required | description | value |
|-----|----------| ------------|---------|
|  ors   | yes |  describes the top level element         |        |
|  ors.info  | yes | adds information used for GPX route responses           |  base_url: "https://openrouteservice.org/",<br>support_mail:"support@openrouteservice.org",<br>author_tag: "openrouteservice",<br>content_licence: "LGPL 3.0"      |
|   ors.services | yes |   holds the services information        |         |
|   ors.services.routing  |  yes |          |         |




https://github.com/GIScience/openrouteservice/blob/1d2837a9d24cfad6840646069234f4f61c40bb57/openrouteservice/src/main/resources/app.config.sample