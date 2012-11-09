# Introduction

# Setup Function API

## director.create(NAME, BACKEND_1 => URL_1, ..., BACKEND_n => URL_n)

With this function you can statically create a fixed cluster of backends to load balance
requests to.

## director.load(NAME, PATH)

With this function you load a dynamically managed cluster to load balance requests to.
These kind of load balancers can by dynamically modified, including adding new backends and removing old ones as well as changing behaviors.

# Handlers API

## director.pass(NAME, [BACKEND])

...

## director.api()

provides a JSON API to the client.

# JSON API

...