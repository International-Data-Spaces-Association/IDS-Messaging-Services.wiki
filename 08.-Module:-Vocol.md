<p align="center">
<img src="https://github.com/International-Data-Spaces-Association/IDS-Messaging-Services/blob/development/ids-messaging-services-b140.PNG">
</p>

## Quick Start
Can be included as a dependency:
```xml
<dependency>
    <groupId>de.fraunhofer.ids.messaging</groupId>
    <artifactId>vocol</artifactId>
    <version>IDS_MESSAGING_SERVICES_VERSION</version>
</dependency>
```

## Theoretical Background
* Similar structure as broker-module, relies on the messaging-module and thus the core-module.
* VocolService as a central point for sending IDS-Messages to the Vocol.
* Pre-built functions in VocolService, instead of having to build the specific message types individually.

## Scope of Functionality
* URL of the VocolService must be known
* Predefined functions in the VocolService: query, boundFullTextSearch, fullTextSearch
* For example, for boundFullTextSearch the targetURI, the searchTerm, the queryScope and the queryTarget are needed

