# Introduction

# Setup Function API

### director.create(NAME, BACKEND_1 => URL_1, ..., BACKEND_n => URL_n)

With this function you can statically create a fixed cluster of backends to load balance
requests to.

### director.load(NAME, PATH)

With this function you load a dynamically managed cluster to load balance requests to.
These kind of load balancers can by dynamically modified, including adding new backends and removing old ones as well as changing behaviors.

# Handlers API

### director.pass(NAME, [BACKEND])

Passes the request to a given load balancer `NAME`.

If `BACKEND` is specified and a non-empty string, the request will not be load balanced but directly handled to the backend identified by this name, if you don't know when to use it, you don't need it.

### director.api()

Provides a JSON API to the client.

# JSON API

...