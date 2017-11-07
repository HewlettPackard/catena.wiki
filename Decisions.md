# Should we use a cloud abstraction layer?

We analyzed two:

* terraform ins't really an abstraction layer. Each cloud provider has a different set of resources.
* libcloud provides some abstraction but as soon as we need more advanced stuff (e.g. creating a VM in a specific network) the functions use different parameters.

**Decision**: We currently don't use any abstraction layer, instead we use the native apis.

# How do we store ssh keys?

## Options

* Encrypt ssh keys, save password in config
    * Additional security
    * The password must be shared for every manual login
* Save ssh keys in database
    * Inconvenient for manual login -> Solution: Provide a way of exporting or creating a temporary additional key
    * Scales better because multiple instances of the api server have access to the keys
* Save ssh keys on disk
    * Convenient if we want to login manually
    * Hard to scale if we have multiple instances of the api

Questions: 

* What happens if we (during development or potentially production) need to log into one of the machines manually?
* One key per installation, blockchain or node?

**Decision:** 1 key per node + 1 key for the jumpbox. We encrypt keys using a password from the config and store them in a database. When we need the key we decrypt it and store it in a temporary file in the ~/.ssh directory of the current user. 

# How do we implement authentication and multi-tenancy

**Decision:** We use keystone as authentication engine. Multi-tenancy can be configured via policy files.

If we deploy on AWS or Azure we need to include a small keystone installation in the image.

# Should we use container

**Decision:** Yes because:

* Easy offline installation (through docker registry)
* One packaging format (instead of multiple: npm, pip, apt, ...)
* Simple versioning
* Support for different distros (we just need a place to run the containers)
* Support for different backends (Kubernetes, Docker Swarm, ...)
* Increased security: Container signing
* Potentially self-healing (i.e. we can make sure that we always have at least 2 miners)

# Implementing service discovery

**Decision:** We use etcd for service discovery because:

* Easy and kind of lightweight
* Using Leases from etcd3 for auto-expiring entries
* Can be used as backend for Vault (secret store)
* Flexibility because it is basically a k/v-store