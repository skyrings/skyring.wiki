SkyRing is a modern, extensible web-based storage management platform which represents the future of storage management. SkyRing deploys, manages and monitors various storage technologies and provides a pluggable framework for tomorrow’s SDS technologies. SkyRing integrates best-of-breed open source components at its core, and integrates with the broader management stack.

The below diagram depicts the whole stack of skyring and its various components

[[images/skyring_arch.png]]

The major components of skyring are

* **Skyring core - management engine**

This is the heart of the stack and takes care of all management activities. This layer maintains a _Mongodb_ database to persist the underlying cluster configurations and its other details. With the help SDS (Software Defined Storage) provides, it provisions and updates the details. Using the SDS providers, this layer provides mechanism for performing any actions over the underlying cluster.

* Skyring core - monitoring engine
* Skyring core - eventing engine
* Provisioning module
* Authentication module
* REST apis
* SDS providers