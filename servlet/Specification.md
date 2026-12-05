# Distributed Web Applications, Redux

## Part I: Interpreting the specification

In its glossary, the [Jakarta Servlet specification](https://jakarta.ee/specifications/servlet/6.1/jakarta-servlet-spec-6.1.html) defines a distributable web application as:

> A web application that is written so that it can be deployed in a web container distributed across multiple Java virtual machines running on the same host or different hosts.

What does this mean in practice?  Why would an application prefer (or not) to be distributable?

[§10.1](https://jakarta.ee/specifications/servlet/6.1/jakarta-servlet-spec-6.1.html#web-applications-within-web-servers) of the specification provides us with some additional context:

> By default, an instance of a web application must run on one JVM at any one time.
> This behavior can be overridden if the application is marked as “distributable” via its deployment descriptor.
> An application marked as distributable must obey a more restrictive set of rules than is required of a normal web application.
> These rules are set out throughout this specification.

Why should there be any limit on the number of JVMs on which a non-distributable web application can run?

We get a further clue in [§7](https://jakarta.ee/specifications/servlet/6.1/jakarta-servlet-spec-6.1.html#sessions), titled "Sessions", within [§7.7.2](https://jakarta.ee/specifications/servlet/6.1/jakarta-servlet-spec-6.1.html#distributed-environments), titled "Distributed Environments", that begins, albeit abruptly, with this sentence:

> Within an application marked as distributable, all requests that are part of a session must be handled by one JVM at a time.

OK, so given this, we can safely infer that §10.1 must refer specifically to stateful web applications, i.e. with per-user application state.

A couple of paragraphs later, we get this:

> The Container Provider can ensure scalability and quality of service features like load-balancing and failover by having the ability to move a session object, and its contents, from any active node of the distributed system to a different node of the system.

From this, we can conclude a few things:

* A distributable web application is one that may run on mulitple JVMs, and whose sessions, i.e. per-user application state, remains accessible beyond the lifespan of the JVM in which it originated.
* A distributable web application offers the following functionality over that of a non-distributable web application, depending, of course, of the capabilities of the application server on which it is deployed:
 <dl>
 <dt>Scalability</dt>
 <dd>The ability to handle an increasingly larger volume of requests/users</dd>
 <dt>High-Availability (QoS)</dt>
 <dd>The ability for user sessions to survive and remain accessible beyond the lifespan of the JVM on which they were created</dd>
 </dl>

While implementations will vary widely between container implementations, high-availability solutions will generally fall into one of two catagories: shared persistence or distributed memory.

### Shared Persistence

Shared persistence is the process by which application state is written to shared storage, e.g. a database, memory datagrid, etc.
This means that sessions can now be accessed by any server, greatly improving the availability of application user state.

However, because any server can also update a given session, if active sessions are cached within the JVM heap of any server, then any updates require cluster-wide invalidation.

```mermaid
flowchart TD
	C1(Client-1)
	C2(Client-2)
	CM(Client-M)
	LB[Gateway]
	subgraph Server-1
		A1[Application]
		SM1[Session Manager]
		A1 --> SM1
	end
	subgraph Server-2
		A2[Application]
		SM2[Session Manager]
		A2 --> SM2
	end
	subgraph Server-N
		AN[Application]
		SMN[Session Manager]
		AN --> SMN
	end
	S[(Shared store)]
	C1 --> LB
	C2 --> LB
	CM --> LB
	LB --> Server-1
	LB --> Server-2
	LB --> Server-N
	SM1 <--> S
	SM2 <--> S
	SMN <--> S
```

#### Shared persistence: Scalability

By delegating the responsibility of storage, a cluster using shared persistence promises linear scalability.

Ignoring constraints of the persistence store itself, for a server of cluster size N, the total heap capacity of the cluster, i.e. the total number of active seessions, can be defined as:

&sum;C<sub>H</sub> = C<sub>H</sub> * N, where C<sub>H</sub> = heap capacity per server

In practice, the scalability of the cluster will ultimately be contrained by the scalability of the shared persistence store itself.

To mitigate the cost of , many implementations leverage some level of session caching within the server.
Session caching, however, introduces consistency challenges.
When a server receives a request for an existing session that exists in the server's cache, we need to be sure that there is not a more recent version in shared persistent store (that was cached on some other cluster member).
Container implementations will have varying solutions for this, ranging from cluster-wide invalidation to pure optimism.
Depending on the mechanism, any associated network overhead becomes increasingly signficant as cluster size increases.

#### Shared persistence: Availability

Using shared persistence, application state availability is largely determined by the availabilty guarantees of the underlying shared persistent store.
Therefore using a fault tolerant persistent store is highly recommended.

#### Shared persistence: Performance

The performance of a deployment using shared persistence for session state can vary widely depending on the container implementation.
Requests for a given session will involve reading from, and ultimately writing to, the shared persistent store.
Implementations may opt to use a local cache of sessions to avoid the need to read from the persistent store.
However, these savings are offset by the need to invalidate the local cache on other cluster members, lest they retain references to outdated state.
For large clusters, the increased network utilisation caused due to invalidations can quickly outweigh the benefits of local caching.

### Distributed caching

A deployment using distributed caching stores copies of session state on other cluster members, i.e. replicas.

```mermaid
flowchart TD
	C1(Client-1)
	C2(Client-2)
	CM(Client-M)
	LB[Gateway]
	C1 --> LB
	C2 --> LB
	CM --> LB
	subgraph Server-1
		A1[Application]
		SM1[Session Manager]
		S1[(Local Store)]
		A1 --> SM1
		SM1 -. Passivate .-> S1
		S1 -. Activate .-> SM1
	end
	subgraph Server-2
		A2[Application]
		SM2[Session Manager]
		S2[(Local Store)]
		A2 --> SM2
		SM2 -. Passivate .-> S2
		S2 -. Activate .-> SM2
	end
	subgraph Server-N
		AN[Application]
		SMN[Session Manager]
		SN[(Local Store)]
		AN --> SMN
		SMN -. Passivate .-> SN
		SN -. Activate .-> SMN
	end
	LB --> Server-1
	LB --> Server-2
	LB --> Server-N
```

The term "replication" is the process by which state is copied to replicas.
The term "full replication" is often used to refer to configurations where the number of replicas is, by definition, the same as the cluster size.

When the number of replicas is a fixed, (usually configurable, value, there are a number of complexities, not present when using full replication:

* Every cluster member must be able to identify which cluster members are replicas of a given session
* Replicas needs to be reassignable as cluster membership size decreases, so that we retain a consistent number of replicas per session

The mechanics of replica assignment will vary between container implementations.

#### Distributed caching: Scalability

In general, for a server of cluster size N, where a given session has R replicas, the total heap capacity of the cluster, i.e. the total number of active seessions, can be defined as:

&sum;C<sub>H</sub> = C<sub>H</sub> * N / R, where C<sub>H</sub> = heap capacity per server

For a deployment using full replication, i.e. where R = N, this becomes:

&sum;C<sub>H</sub> = C<sub>H</sub>

Therefore, a deployment using full replication cannot scale its heap capacity by adding new cluster members, since each cluster member must store every session created by every cluster member.
To mitigate this, distributed caching systems, especially those using full replication, often employ some type of local passivation, where excess/idle state is migrated from JVM heap to durable storage, often to the local filesystem.

#### Distributed caching: Availability

In a deployment using distributed caching, the availability of user state is directly determined by the number of replicas.
This means that a deployment configured to use R replicas can lose R - 1 members without losing any user state, without regard to how replicas are assigned.
Therefore, a deployment using full replication can lose N - 1 members, i.e. all but 1, without losing user state.

Because, the availability of application state is inversely proportional to the cluster's ability to scale its effective heap size, full replication should be reserved for use by small clusters.
For large clusters, most users should opt for the smallest number of replicas allowable given the resilience needs of the application.

#### Distributed caching: Performance

In a deployment using distributed caching, the performance of a given request for a session will vary depending on whether the server is a replica of the session state.
Generally, if the target server is a replica, the overhead will be less than that of shared persistence, or more if not.
Therefore, the key to the performance of a distributed deployment using distributed caching is highly dependent on the ability of the cluster's reverse proxy to forward requests to server that is a replica of the associated session.
We will explore session affinity in detail in a later section.

## Distributable web applications, in practice

We started this section by looking at how the Jakarta Servlet specification defines a distributable web application:

> A web application that is written so that it can be deployed in a web container distributed across multiple Java virtual machines running on the same host or different hosts.

Next time, we will explore exactly what it means to write an application "so that it can be deployed in a web container distributed across multiple [JVMs]".

*Paul Ferraro*<br>*Software Developer, IBM*<br/>*Clustering lead for WildFly and JBoss Enterprise Application Platform*

[Part II: Concurrency &raquo;](Concurrency.md)
