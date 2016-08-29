SkyRing is a modern, extensible web-based storage management platform which represents the future of storage management. SkyRing deploys, manages and monitors various storage technologies and provides a pluggable framework for tomorrow’s SDS technologies. SkyRing integrates best-of-breed open source components at its core, and integrates with the broader management stack.

The below diagram depicts the whole stack of skyring and its various components

[[images/skyring_arch.png]]

The major components of skyring are

* **Skyring core - management engine**

This is the heart of the stack and takes care of all management activities. This layer maintains a _Mongodb_ database to persist the underlying cluster configurations and its other details. With the help of SDS (Software Defined Storage) provides, it provisions and updates the details. Using the SDS providers, this layer provides mechanism for performing any actions over the underlying cluster.

This module provides various helper mechanisms like asynchronous task management, logging of audit data, locking of entities while update actions. This module also provides generic wrappers around specific systems like hardware provisioning, storage provisioning, authentication etc.

* Skyring core - monitoring engine

Monitoring engine is responsible for getting time series data fetched and maintained properly for underlying clusters and their components. Skyring uses _Graphite, Carbon_ and _Whipsper_ combination to maintain time series data. The underlying cluster and its components run a daemon _Collectd_ to push the details directly to the graphite DB, and then monitoring module in Skyring takes care of all the required manipulations, calculations etc to make sure this time series data can be presented more meaningfully to end user.

* Skyring core - eventing engine
* Provisioning module
* Authentication module
* REST apis
* SDS providers