Talk is designed from the ground up to run efficiently on a single server for small communities or deployed across complex environments to achieve high scale and availability.

Talk consists of three components:

1. An Application server 
1. A Mongo database
1. A Redis cache

## Application Server

The Talk Server can be scaled vertically, horizontally or as microservices.

Single server solutions can be vertically scaled to handle load. This should suffice for small to medium scale clients who do not demand high availability.

Talk naturally scales horizontally, allowing for high availability, auto-scaling etc...

Talk servers can be deployed as microservices. While the application is a single repo monolith, it is a highly modular single repo monolith. Different server can be configured at launch time to only provide certain bundles of functionality. This, in conjunction with Talk's queue, allows the functionality to be sliced up in a variety of ways. For example, a culuster of public fe servers can serve only public endpoints, admin section endpoints could be served in a private environment while a jobs processing cluster runs in another location.

## Database

Mongo provides [proven scalability](https://www.mongodb.com/mongodb-scale).

Talk's schema is Normalized, minimizing data duplication. 

All queries are run against indexes. Table scans are not allowed.

Whenever possible, we use the [Atomic Operations](https://docs.mongodb.com/v3.2/tutorial/model-data-for-atomic-operations/). This has a few nice effects:
* makes database actions as fast as possible and 
* keeps data transfer between the app and db servers as low as possible.
* simplifies code structure

For more complex operations, we rely heavily on [Aggregation Pipelines](https://docs.mongodb.com/v3.2/core/aggregation-pipeline/). 

## Cache

We use Redis to cache commonly used data, such as authorization.

As we progress, we will tune our caching model on an item by item and endpoint by endpoint basis.

We have a thin Redis wrapper that will allow us to custom tune at the item and api levels to optimize for varying workloads.

## Queue 

Talk uses [kue](https://github.com/Automattic/kue) as a Redis backed internal Pub/Sub Queuing system. All tasks that do not need to complete before a server returns a response are sent through this system. 

This architecture allows horizontal scaling without the fear of duplicated or stacking jobs.

We chose Kue so that Talk would remain a complete solution out of the box. If you want to use another Queue, let us know and we can work with you to create the bindings.