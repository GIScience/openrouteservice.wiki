# Introduction

Configuration of setting up your own **openrouteservice** instance is made with a app.config file formatted as JSON.
This config file controls which geographic area is covered, which services are enabled and for which routing profiles graphs will be built for.

# Settings

| key | description | example |
|-----|-------------|---------|
|  `ors`   |    describes the top level element         |       |
|  `ors.info`   |             |  info: {<br>
      base_url: "https://go.openrouteservice.org/",<br>
      support_mail: "support@openrouteservice.org",<br>
      author_tag: "openrouteservice",<br>
      content_licence: "Apache License 2.0"<br>
    }       |
|     |             |         |

- ors

- ors.info

- ors.services

- 


https://github.com/GIScience/openrouteservice/blob/1d2837a9d24cfad6840646069234f4f61c40bb57/openrouteservice/src/main/resources/app.config.sample