## **The documentation for openrouteservice can now be found at [http://giscience.github.io/openrouteservice](http://giscience.github.io/openrouteservice). The information on this wiki will no longer be updated!**


***


**1. [Installation and usage](Installation-and-Usage)**
 * [Running with Docker (recommended)](Running-with-Docker)
 * [Building from source](Building-from-Source)
 * [System Requirements](System-Requirements)
 * [Configuration-(app.config)](Configuration-(app.config)) 
 * [Advanced Docker Setup](Advanced-Docker-Setup)

**2. [Data](Data)**

**3. [Documentation](Documentation)**
 * [API documentation](API-Documentation)
 * [Travel Speeds](Travel-speeds)
 * [Tag Filtering](Tag-Filtering)
 * [Extra Info Availability](Extra-Info-Availability)

**4. [Contributing](Contributing)**
 * [Code](Contributing-Code)
 * [Translations](Contributing-Translations)

# Openrouteservice

- [master](https://github.com/GIScience/openrouteservice) [![Build Status](https://travis-ci.org/GIScience/openrouteservice.svg?branch=master)](https://travis-ci.org/GIScience/openrouteservice)
- [development](https://github.com/GIScience/openrouteservice/tree/development) [![Build Status](https://travis-ci.org/GIScience/openrouteservice.svg?branch=development)](https://travis-ci.org/GIScience/openrouteservice)

The **openrouteservice API** provides global spatial services by consuming user-generated and collaboratively collected free geographic data directly from [OpenStreetMap](http://www.openstreetmap.org). It is highly customizable, performant and written in Java.

The following services are available via a RESTful interface served by Tomcat.
- **Directions** - Returns a route between two or more locations for a selected profile with customizable additional settings and instructions.
- **Isochrones** - Obtains areas of reachability from given locations.
- **Matrix** - Computes one-to-many, many-to-one or many-to-many routes for any mode of transport provided by openrouteservice.

To play around with openrouteservice you may use our [demonstration server](https://maps.openrouteservice.org) which comes with both the backend and a [frontend](https://github.com/GIScience/openrouteservice-app). Or simply sign up for an [API key](https://openrouteservice.org) and fire your requests against the API directly.

Please note that openrouteservice uses a forked and edited version of [graphhopper 0.13](https://github.com/GIScience/graphhopper) which can be found [here](https://github.com/GIScience/graphhopper).

[![ors client accessibility](https://user-images.githubusercontent.com/23240110/30385487-9eac96b8-98a7-11e7-9357-afd4df8fccdf.png)](https://openrouteservice.org/reach)

**Note**
- Our geocoding API is a separate service running the stack built around [**Pelias**](https://github.com/pelias/pelias).
- Our locations/API is another service which we have coined **openpoiservice** which can be found [here](https://github.com/GIScience/openpoiservice).


## Changelog/latest changes

For a list of changes in different releases and those that are scheduled for the next release, take a look at our 
[changelog](https://github.com/GIScience/openrouteservice/blob/master/CHANGELOG.md)
