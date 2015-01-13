_Disclaimer: This is still a work in progress and is subject to change._

## Background
Swarm is basically a clustering solution for docker.  Different discovery mechanisms can be used to specify the list of docker daemons (etcd, consul, zookeeper, flat file, inline, or swarm's hosted service).  The swarm server basically acts as a proxy and multiplexer for the docker daemons in the cluster.  Using a scheduler and different resource constraint specifications, the swarm server decides which docker daemon to deploy a container to if possible.  It also wraps the existing docker API and commands introducing a couple new APIs and modifying some API responses.

Although there are multiple discovery mechanisms, both the swarm server and agent must agree on the discovery service used.

**Swarm agents** don’t need to be installed on the same host as the docker daemon it’s monitoring.  They basically register the docker daemon to the cluster using the same discovery mechanism (hosted discovery server, etcd, etc…) as the swarm server.  From empirical usage, it doesn't look like the swarm agent needs to continue running (at least for the hosted discovery service).

For example:

The swarm agent that registered the following docker daemon hasn't been running for a long while now, but the hosted service still reports the docker daemon as being part of the cluster.

https://discovery-stage.hub.docker.com/v1/clusters/0e9911cb7a8bf65d2f61fbe8b9d13ea6

The swarm agent take an optional heartbeat, except the loop for the heartbeat just constantly re-registers the docker daemon to the cluster.  I haven't seen any place where the docker daemon is de-registered from the cluster.  I haven't examined the code for the other discovery mechanisms yet.

**Swarm server** obtains list of docker daemons from the discovery service and monitors whether docker daemon nodes are up or down.

## DB tables
```
start swarm_cluster
ref host
int port
string discovery_spec
end swarm_cluster

map swarm_cluster host
```

Since new discovery mechanisms are being added (zookeeper was newly added since a week ago), we've kept the **discovery_spec** a generic string.  It will basically contain the same string after the _--discovery_ in the command line.

**port** will be the listening port for the swarm server.

_TBD: Extend "container" resource or add a new flag to it to specify the rancher agent to execute in the swarm server._

### TLS
May potentially add these as nullable fields to "swarm_cluster" resource or create a new resource for this (I'm leaning towards creating a new resource for this and have an optional reference to it from swarm_cluster):

* cacert
* cert
* key

(Last week, this feature wasn't working in swarm.  I've seen some pull request and discussions around this area since.  I think the current plan is these certs and key should be the same used across all the docker daemons in the cluster.  TODO: I still need to look at how we handle certs and keys elsewhere in cattle).

## API and workflow

/v1/swarmclusters
* POST
 * precondition: a host needs to be created first
 * If no discovery_spec is specified, we can default to either:
    * the hosted service in which case we call "swarm create" which basically does an HTTP post to get back a unique *token* (seems like a security risk since there's no auth for this)
    * or we generate a flat file config referenced by the swarm server
    * or we restart the swarm server with an inline list (doesn't seem like this would scale well)
 * deploy swarm server via rancher-agent optionally copying the cacert, cert, and key files to host
 * starts swarm server discovery_spec and optional TLS parameters
* DELETE (since a swarmcluster has a host, this will just delete the swarm cluster but keep the host.  it will also delete all the swarmclusterhostmaps associated with this swarmcluster)

/v1/swarmclusterhostmaps
* POST (basically the add host command.  registers docker daemon node to swarm server using the same discovery mechanism specified by swarmcluster)
* DELETE (basically the remove host command.  de-registers docker daemon node from swarm server using the same discovery mechanism specified by swarmcluster)

## UI

### Swarm cluster creation
(NOTE: This is very dependent on how the UI flow is)

UI will have to make the following API calls:
 1. Create *host*
 2. (Optional) Create resource storing the cacert, cert, and key
 3. Create *swarmcluster*
 4. Not sure if we want to auto-activate it or not

TBD: Do we want bulk registration (or updates) of swarm nodes?

### Gathering data for displaying in UI

TBD: Very dependent on how the UI looks like

### Deploy container
When we deploy a container on a host that is also a swarm server, we'll have to specify whether to:

1) deploy to this specific host
* Create **container** resource (existing flow that connects the docker daemon running on the host)

2) or deploy to the swarm server (with optional constraint specification)
* Create **container** resource with optional constraint environment variable
* Still execute "docker" like in #1, except with the -H parameter pointing to the swarm server

## Swarm server deployment
We will dockerize the swarm server and deploy it similar to the network agent. [TODO: Provide more details]

## Use cases
1) Precondition: Swarm cluster does not currently exist.  Swarm cluster is newly configured, deployed, and managed by rancher. [TODO: Provide more details]

2) Precondition: Swarm cluster already exists.  User will have to provide the specifications for the existing swarm cluster for rancher to import the cluster information.  See *Import feature* below.

## Scheduler
We continue to use the swarm scheduler for now and potentially plug in our own scheduler in the future if necessary.  (Once again, I've seen several discussions or pull requests around this area since last week).

## Failures and other scenarios

Rancher agent will monitor the health of the swarm server and provide this information back to cattle.  This includes whether the swarm server is running or not and the current cluster definition (in case cluster definition is changed outside of rancher).

TODO: Look at rancher-agent more closely including the "process_watcher"

## Import feature
We've decided this should be implemented in a subsequent phase.  But I don't think this should be very difficult.  The user would just have to provide the specifications for the swarm server (the most important part being the discovery mechanism used).  Cattle can then make a call to the swarm server:

```
$ swarm list --discovery ${discovery_spec}
```

to gather the list of docker daemons in the swarm cluster.  With the docker daemon information, we should be able to create the necessary rancher resources (TODO: Still need to investigate this more).