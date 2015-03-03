## Background
Most docker daemon by default only expose the local linux socket /var/run/docker.sock

However, swarm requires a TCP connection to connect to the docker daemons within the cluster.  Also, exposing a TCP port without TLS enabled is a big security risk.

Summary of plan:
* Generate certificate authority (CA) cert to be used for all certificate generation (socat/docker daemon, swarm server, and client)
* When a host is added to a cluster, we can deploy a container to that host.  That container would run socat with the necessary server cert.  socat will expose a TLS enabled port (2377) for /var/run/docker.sock
* When a cluster is activated, we deploy a container to the managing host for the cluster.  This container would run the swarm server using the swarm cert.
* When a container is deployed to a cluster, the python-agent connects to the swarm server using the client cert

## Discussion questions and remaining tasks
### Modifications to certificates data/resource model

Current:

    * 'certificate' resource has 3 String fields: 'certChain', 'cert', 'key'
    * 'cluster' resource has a 'certificateId' reference to a certificate resource

Proposed:

    * 'certificate' resource will have 2 String fields: 'cert' and 'key'.  
      And a 'ca' field which is a reference to another certificate resource.
      If the 'ca' field is null, we assume this certificate is the CA.

    * Move the 'certificateId' to the 'host' resource since we'll need to keep track of
      certificates on a per host basis.
           * host:certificate (cert, key, and ca will be used when starting up socat)
           * cluster:certificate (cert, key, and ca will be used when starting up swarm manage server)

    * 'cluster' resource will need another field (possibly 'clientCertificateId') to use when
      connecting to the swarm server

    * In the 'cluster' resource, possibly expose the 'managingHostId' field so the user can override this.
      We'll probably still continue to have the cattle server manage this.

### Questions

* TBD: Do we generate this CA upon cattle server startup? _Follow up question_: Do we want to deploy socat for all hosts regardless of whether the host is in a cluster or not?

* Any security aspect of just storing all these certs in the DB?

* Should we use port 2377 for socat so we don't interfere with boot2docker, rancheros, and other systems that auto-generates certs?


## Certificate Authority (CA) generation

1. openssl genrsa -aes256 -out ca.key 2048
2. openssl req -new -x509 -days 365 -key ca.key -sha256 -out ca.crt

## Server certificate generation for use when starting socat
> NOTE: Replace son-dev with appropriate name of host

> NOTE: Replace IP addresses with appropriate values.  I need to confirm but I believe whatever is in the subjectAltName should make when is entered in the registry for the swarm cluster.

1. openssl genrsa -out server.key 2048
2. openssl req -subj "/CN=son-dev" -new -key server.key -out server.csr
3. echo subjectAltName = IP:104.154.43.165,IP:127.0.0.1 > server.cnf
4. openssl x509 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -extfile server.cnf

Starting socat:
> We can create a new docker image that takes the URL + auth token to pull down the certificate files from cattle and start the socat process.  I've created something similar to this already for the swarm process.

1. cat server.key server.crt > server.pem
2. sudo socat openssl-listen:2376,reuseaddr,cert=/home/sonchang/server.pem,cafile=/home/sonchang/ca.crt,fork UNIX:/var/run/docker.sock

## Swarm certificate generation
1. openssl genrsa -out swarm.key 2048
2. openssl req -subj '/CN=104.154.43.165' -new -key swarm.key -out swarm.csr
3. Create the following file (swarm.cnf):
subjectAltName = IP:104.154.43.165,IP:127.0.0.1
extendedKeyUsage = clientAuth,serverAuth
4. openssl x509 -req -days 365 -in swarm.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out swarm.crt -extfile swarm.cnf

Start swarm server:
> In my POC, I decided to use nodes:// as the discovery mechanism (which is just passing all the cluster info in the commandline)

> I've also created a new docker image that pulls down the certificate data from cattle and starts up the swarm process

sudo swarm manage nodes://104.154.43.165:2376,146.148.88.40:2376 --tlsverify --tlscacert=ca.crt --tlscert=swarm.crt --tlskey=swarm.key --host=0.0.0.0:9000 &

## Client certificate generation
1. openssl genrsa -out client.key 2048
2. openssl req -subj '/CN=client' -new -key client.key -out client.csr
3. Create the following file (client.cnf):
extendedKeyUsage = clientAuth
4. openssl x509 -req -days 365 -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out client.crt -extfile client.cnf

docker -H tcp://104.154.43.165:9000 --tlsverify --tlscacert=ca.crt --tlscert=client.crt --tlskey=client.key ps
