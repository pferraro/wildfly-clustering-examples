# Distributed Web Applications, Redux, Part IV

In a typical distributable web application deployment, clients access an appication via a single IP address and port (usually 443, or 80 if you're basic), normally resolved from the domain of the target URL.
That request will route to a network switch, that will utimately route to a gateway with the following responsibilities:

1. Perform a TLS handshake with the client
1. Decrypt the HTTP request
1. Determine a forwarding target and forward the request
1. Encrypt HTTP response from target and deliver to client

We often use the term "load balancing" to refer to step 3, and thus often refer to the gateway as a "load balancer".
Ironically, for the vast majority of distributed web applications, a load balancer does very little actual load balancing.

## Session Affinity

Consider the an initial request made by a client.
When that request arrives at the gateway, the load balancer is free to choose a server to which to forward the request, ideally to the server with the lowest estimated load.
After selecting the target server, it forwards the request, and delivers the response back to the client.
If the handling of that request established a session, and the targer server performs any type of session caching (and it most likely does), we should prefer that the load balancer prefer to forward future request for that session to the same target server.
In other words, the session has an affinity for that target server.

There are many mechanisms by which load balancers track session affinity, most rely on cookies.
If a request arrives with a cookie specifying a session affinity, server target selection will honor this (if possible), bypassing its normal load balancing logic.

In the [previous section](Mutability.md), we evaluated a servlet filter that tracks unique request identifiers via a mutable session attribute.
We used our [companion project](Concurrency.md#companion_project) to validate that the implementation is thread-safe.
When testing with multiple servers, our test would load balance initial requests for a client, but would send subsequent requests to the same server.
This was meant to simulate perfect session affinity.

This system works generally well, but there are many conditions where session affinity cannot be honored.
If the server for which a given session has affinity:

* was stoppped, e.g. to upgrade the application, application server, operating system, etc.
* fails a health check, e.g. long garbage collection cycle, etc.; or the forwarded requests returns a 503 response, indicating that it is temporarily unavailable, e.g. overloaded, shutting down, etc.
* ...

Given that serveral of these conditions are not failure conditions, we should these conditions to be handled without further errors.
After all, high-availability is one of the primary motivations for using a distributed application.
That said, even non-failure conditions can be particularly challenging to accommodate.

Consider a client whose session has affinity for server-X.
Server-X needs to be stopped for scheduled maintenance.
When the gateway receives a request for this session, and it detects that server-X is not available, it needs to choose a new target server.
Let's say it detects server-Y.
However, a concurrent request for the same session arrive soon after.
The cookie tracking its session affinity still indicates an affinity for server-X.
If the load balancer is particular clever, it may have a record of the new session affinity.
Most likely, however, it does not, and will choose a new target server, this time selecting server-Z.
Consequently, the system has 2 requests for the same session being forwarded to 2 different servers.

This is far from an exception case, as the initiating cause was not a failure, but a routine dev-ops procedure.
What do you expect will happen?

Let's use our companion project to see how different servlet containers handle this situation.
The following commands will deploy our test application and filter to a cluster of 4 servers, using 1 client, 100 requests, using 2 threads, but where each request has a 10% chance of being directed to a different server, after which subsequent requests will have affinity for that new server.

OpenLiberty:

```bash
$ mvn verify -pl servlet -Dtest.container=openliberty -Dtest.filter=atomic -Dtest.set-on-mutate=true -Dtest.servers=4 -Dtest.requests=100 -Dtest.threads=2 -Dtest.failover-ratio=0.1 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.502752158S
	Session: I20BUsVyvoqI4MWod4ncizp
		Recorded request IDs: [0, 2, 1, 4, 3, 5, 6, 8, 7, 8, 7, 9, 10, 11, 12, 13, 14, 15, 17, 16, 16, 17, 18, 19, 21, 20, 23, 22, 24, 25, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 41, 42, 43, 44, 45, 46, 48, 47, 49, 50, 51, 52, 54, 53, 56, 55, 57, 58, 59, 60, 62, 61, 64, 63, 66, 65, 67, 68, 68, 69, 70, 71, 71, 70, 73, 72, 74, 75, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89]
		  Sorted request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 7, 8, 8, 9, 10, 11, 12, 13, 14, 15, 16, 16, 17, 17, 18, 19, 20, 21, 22, 23, 24, 25, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 68, 69, 70, 70, 71, 71, 72, 73, 74, 75, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 89
		server-2: 89
		server-3: 89
		server-4: 0
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT0.502752158S
Lost sessions:
	0
Stale reads (out of 100):
	10
Lost writes (out of 100): server-1
	0
Lost writes (out of 100): server-2
	0
Lost writes (out of 100): server-3
	0
Lost writes (out of 100): server-4
	89
****************************************************************
```

Payara:

```bash
$ mvn verify -pl servlet -Dtest.container=payara -Dtest.filter=atomic -Dtest.enable-workarounds=true -Dtest.servers=4 -Dtest.requests=100 -Dtest.threads=2 -Dtest.failover-ratio=0.1 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.450988553S
	Session: 8e85c5abd2a6e2b24435b96ecb2c
		Recorded request IDs: [0, 1, 2, 4, 3, 5, 6, 7, 8, 10, 9, 11, 12, 14, 13, 16, 15, 18, 17, 19, 20, 22, 21, 23, 24, 25, 26, 27, 28, 29, 25, 30, 31, 32, 33, 34, 35, 36, 37, 38, 40, 39, 41, 42, 44, 43, 45, 46, 46, 47, 48, 49, 50, 52, 51, 53, 54, 54, 55, 56, 57, 58, 59, 59, 60, 61, 62, 63, 64, 64, 65, 66, 67, 68, 69, 69, 70, 70, 71, 72, 74, 73, 75, 76, 78, 77, 80, 79, 82, 81, 84, 83, 86, 85, 88, 87, 89, 90, 92, 91]
		  Sorted request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 46, 47, 48, 49, 50, 51, 52, 53, 54, 54, 55, 56, 57, 58, 59, 59, 60, 61, 62, 63, 64, 64, 65, 66, 67, 68, 69, 69, 70, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 92
		server-2: 92
		server-3: 92
		server-4: 92
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT0.450988553S
Lost sessions:
	0
Stale reads (out of 100):
	7
Lost writes (out of 100): server-1
	0
Lost writes (out of 100): server-2
	0
Lost writes (out of 100): server-3
	0
Lost writes (out of 100): server-4
	0
****************************************************************
```

Tomcat:

```bash
$ mvn verify -pl servlet -Dtest.container=tomcat -Dtest.filter=atomic -Dtest.set-on-mutate=true -Dtest.servers=4 -Dtest.requests=100 -Dtest.threads=2 -Dtest.failover-ratio=0.1 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.222071459S
	Session: 205FABAE2831894342FF2D80C9840B13
		Recorded request IDs: [0, 1, 1, 2, 3, 5, 4, 7, 6, 9, 8, 10, 11, 12, 13, 15, 14, 17, 16, 18, 18, 20, 19, 21, 22, 24, 23, 26, 25, 28, 27, 29, 29, 30, 31, 32, 33, 35, 34, 37, 36, 38, 39, 41, 40, 43, 42, 45, 44, 46, 47, 49, 48, 50, 51, 53, 52, 55, 54, 57, 56, 59, 58, 60, 61, 62, 63, 65, 64, 66, 66, 68, 67, 69, 70, 71, 72, 74, 73, 75, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 93, 92, 94]
		  Sorted request IDs: [0, 1, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 94
		server-2: 94
		server-3: 94
		server-4: 94
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT0.222071459S
Lost sessions:
	0
Stale reads (out of 100):
	5
Lost writes (out of 100): server-1
	0
Lost writes (out of 100): server-2
	0
Lost writes (out of 100): server-3
	0
Lost writes (out of 100): server-4
	0
****************************************************************
```

WildFly:

```bash
$ mvn verify -pl servlet -Dtest.container=wildfly -Dtest.filter=atomic -Dtest.servers=4 -Dtest.requests=100 -Dtest.threads=2 -Dtest.failover-ratio=0.1 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.807578256S
	Session: QaeZ2yIIfDeYs750BLuaUV2jjCITJDeQwD0RZ2fB
		Recorded request IDs: [0, 1, 3, 2, 5, 4, 6, 7, 9, 8, 10, 11, 13, 12, 15, 14, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 28, 27, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 40, 39, 41, 42, 43, 44, 45, 47, 46, 48, 49, 50, 51, 52, 53, 54, 55, 57, 56, 58, 59, 60, 61, 62, 63, 65, 64, 67, 66, 69, 68, 70, 71, 73, 72, 75, 74, 77, 76, 79, 78, 80, 81, 82, 83, 84, 85, 87, 86, 89, 88, 90, 91, 92, 93, 95, 94, 97, 96, 98, 99]
		  Sorted request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 99
		server-2: 99
		server-3: 99
		server-4: 99
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT0.807578256S
Lost sessions:
	0
Stale reads (out of 100):
	0
Lost writes (out of 100): server-1
	0
Lost writes (out of 100): server-2
	0
Lost writes (out of 100): server-3
	0
Lost writes (out of 100): server-4
	0
****************************************************************
```

When requests have a 10% chance of being forwarded to a different server, we finally see variations in the capabilities of our distributed containers.

In OpenLiberty, Payara, and Tomcat, approximately 5-10% of requests read a state request identifier, proportional to our failover ratio.
There are at least possible reasons for this.

### Lack of concurrency controls on failover

In the previous execution, we used 2 threads per client.
Consider the following sequence of events of concurrent 2 request threads for the same session forwarded to a new failover target:

```mermaid
sequenceDiagram
	Thread1 ->>+ SessionManager: Find session
	Thread2 ->>+ SessionManager: Find session
	SessionManager ->>+ SharedPersistence: Load session
	SessionManager ->>+ SharedPersistence: Load session
	SharedPersistence ->>- SessionManager: Deseriailise session
	SharedPersistence ->>- SessionManager: Deseriailise session
	SessionManager ->>- Thread1: return session
	SessionManager ->>- Thread2: return session (copy)
```

In the event that the load balancer selects a new server target for 2 concurrent requests, these requests can arrive on a server whose session state is serialised.
If both threads are allowed to deserialise that state, each thread will now operate on a separate object instances of the same session attribute.
Even though our session attribute is an AtomicInteger, each request thread will end up reading and increment separate object instances.
This is reflected in the report as a stale read.

### Specification violation

Consider the following sequence of events of 2 concurrent request threads for the same session, where one is forwarded to the server for which the session has affinity, while the other is directed to a new failover target:

```mermaid
sequenceDiagram
    Actor Client
    Actor Admin
    Client ->>+ Gateway: Request with affinity for Server1
	Gateway ->>+ Server1: Forward request
	Admin ->> Server1: Initiate shutdown
	Server1 ->> Server1: Read session
	Server1 ->> Server1: Modify session
    Client ->>+ Gateway: Request with affinity for Server1
	Gateway ->>+ Server1: Forward request
	Server1 ->>- Gateway: 503 response
	Gateway ->>+ Server2: Failover
	Server2 ->> Server2: Read session (dirty)
    Server1 ->> Server1: Persist/Replicate session (will be lost)
    Server1 ->>- Gateway: response
    Gateway ->>- Client: response
    Server2 ->> Server2: Update session
    Server2 ->> Server2: Persist/Replicate session (overwrite)
    Server2 ->>- Gateway: response
    Gateway ->>- Client: response
```

In the event that a request is concurrent with a failover request, without cluster-wide concurrency controls, each server will permit reads/writes for the same session.
This can result in a dirty read, and lost write.

You may recall from previous sections, [&sect;7.7.2 of the Jakarta Servlet specification] begins with this requirement for distributed containers:

> Within an application marked as distributable, all requests that are part of a session must be handled by one JVM at a time.

Any distributed container that does not enforce this will interfere with application concurrency controls, and therefore violate the servlet specification.

Notably, WildFly does enforce this requirement, by default, and thus is able to handle failover requests without dirty reads or losing writes.

## Is session affinity really necessary?

While proposing a fix to Spring Session, I referenced the above requirement from the servlet specification, and was given a rather perplexing response:

> I'm afraid the excerpt you're quoting isn't really applicable to modern environments, as nowadays we typically have a round robin based load-balancers that distribute requests evenly between the nodes in a cluster.
> Spring Session is exactly here to address that scenario so that users don't have to resort to anti-patterns like sticky sessions (which is something Servlet spec seems to suggest there).

Amazing! :tada:
According to the folks at Spring Session, session affinity is a relic of the past!
"Modern" applications can be both stateful and use load balancing without concerns for session affinity!

Great! Let's simulate a round-robin reverse proxy using our companion project by setting the failover-ratio to 100%.

Before testing with any concurrency, let's verify that each containers can handle a single client making sequential requests to a cluster of 4 servers using a failover-ratio of 100%, i.e. round-robin.
Even though we are distributed requests to each server, no server access the same session at the same time.


OpenLiberty:

```bash
$ ./mvnw verify -pl servlet -Dtest.container=openliberty -Dtest.container.compliance=true -Dtest.filter=atomic -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.881153499S
	Session: QTCXGmcktv10RquzT8qS93y
		Recorded request IDs: [0, 1, 1, 1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 5, 5, 5, 6, 7, 7, 7, 7, 7, 7, 8, 8, 8, 8, 8, 8, 9, 9, 9, 9, 10, 10, 10, 10, 10, 10, 11, 11, 12, 12, 12, 12, 12, 13, 13, 13, 13, 14, 14, 14, 14, 15, 15, 15, 15, 15, 15, 16, 16, 17, 18, 19, 19, 20, 20, 20, 21, 21, 21, 21, 21, 22, 22, 22, 23, 23, 23, 23, 23, 23, 23, 23, 23, 24, 24, 24, 25, 25, 25, 26, 27, 27, 27, 27]
		  Sorted request IDs: [0, 1, 1, 1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 5, 5, 5, 6, 7, 7, 7, 7, 7, 7, 8, 8, 8, 8, 8, 8, 9, 9, 9, 9, 10, 10, 10, 10, 10, 10, 11, 11, 12, 12, 12, 12, 12, 13, 13, 13, 13, 14, 14, 14, 14, 15, 15, 15, 15, 15, 15, 16, 16, 17, 18, 19, 19, 20, 20, 20, 21, 21, 21, 21, 21, 22, 22, 22, 23, 23, 23, 23, 23, 23, 23, 23, 23, 24, 24, 24, 25, 25, 25, 26, 27, 27, 27, 27]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 0
		server-2: 0
		server-3: 26
		server-4: 26
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT0.881153499S
Lost sessions:
	0
Stale reads (out of 100):
	72
Lost writes (out of 100): server-1
	27
Lost writes (out of 100): server-2
	27
Lost writes (out of 100): server-3
	1
Lost writes (out of 100): server-4
	1
****************************************************************
```

Payara Micro:

```bash
$ ./mvnw verify -pl servlet -Dtest.container=payara -Dtest.filter=atomic -Dtest.enable-workarounds=true -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.85696899S
	Session: 224526eab4257fdc18b6fb1781ec
		Recorded request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
		  Sorted request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 99
		server-2: 99
		server-3: 99
		server-4: 99
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT0.85696899S
Lost sessions:
	0
Stale reads (out of 100):
	0
Lost writes (out of 100): server-1
	0
Lost writes (out of 100): server-2
	0
Lost writes (out of 100): server-3
	0
Lost writes (out of 100): server-4
	0
****************************************************************
```

Tomcat:

```bash
$ ./mvnw verify -pl servlet -Dtest.container=tomcat -Dtest.filter=atomic -Dtest.enable-workarounds=true -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT0.366312412S
	Session: 53E1AF68EDD3619AD69CE55D49A194FD
		Recorded request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95]
		  Sorted request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 95
		server-2: 95
		server-3: 95
		server-4: 95
	Client failures: 0
	Unexpected response status codes:
		500: 4
----------------------------------------------------------------
Execution time:
	PT0.366312412S
Lost sessions:
	0
Stale reads (out of 100):
	0
Lost writes (out of 100): server-1
	4
Lost writes (out of 100): server-2
	4
Lost writes (out of 100): server-3
	4
Lost writes (out of 100): server-4
	4
****************************************************************
```

WildFly:

```bash
$ ./mvnw verify -pl servlet -Dtest.container=wildfly -Dtest.filter=atomic -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

```
****************************************************************
Client #1:
	Execution time: PT1.042502769S
	Session: 83F9zcnTkVShvxSOpPE-eIKlRuFa2ehPareI3X8S
		Recorded request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
		  Sorted request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
		Expected request IDs: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
	Last request ID:
		server-1: 99
		server-2: 99
		server-3: 99
		server-4: 99
	Client failures: 0
----------------------------------------------------------------
Execution time:
	PT1.042502769S
Lost sessions:
	0
Stale reads (out of 100):
	0
Lost writes (out of 100): server-1
	0
Lost writes (out of 100): server-2
	0
Lost writes (out of 100): server-3
	0
Lost writes (out of 100): server-4
	0
****************************************************************
```

OK, so right out of the gate, we are off to a rocky start.

In the report, the number of stale reads is computed by counting the number of duplicate request identifiers recorded per response.
Lost writes are computed by subtracting the number of stale reads from the difference between the last request identifer per server and the expected value.

OpenLiberty exhibits an alarming number of stale reads and lost writes.
A request received on a server is permitted to read stale session data before the asynchronously replicated state from a previous request from another server was received.

Tomcat also has issue, although it only manifests the first time a server receives a request for the session.
The consequence, however, is worse, since the inability to locate a session attribute (that was set on creation, no less!) causes the request to fail.

Meanwhile, Payara and WildFly are able to process all sequential requests successfully without any stale reads.

Remember that this run used sequential requests, whereas "modern" web applications usually involve some level of concurrent requests for the same user.
Let's make perform a number of executions of our test harness with a failover-ratio of 100%, but with an increasing number of of threads.
For brevity, let's convert the report to a graph:

```mermaid
xychart
	title "Session consistency without affinity"
	x-axis "" [1, 2, 3, 4, 5, 6, 7, 8]
	y-axis "Stale reads (percentage)" 0 --> 100
	line "OpenLiberty" [72, 78, 81, 85, 87, 89, 85, 82]
	line "Payara Micro" [0, 42, 52, 64, 64, 59, 71, 65]
	line "Tomcat" [0, 37, 43, 59, 64, 63, 67, 60]
	line "WildFly" [0, 0, 0, 0, 0, 0, 0, 0]
```

```mermaid
xychart
	title "Session consistency without affinity"
	x-axis "" [1, 2, 3, 4, 5, 6, 7, 8]
	y-axis "Lost writes per server (average)" 0 --> 10
	line "OpenLiberty" [7.5, 1, 1, 1, 3, 4.75, 7.5, 4.25]
	line "Payara Micro" [0, 0, 0.75, 0.5, 0, 1.5, 0.75, 2]
	line "Tomcat" [4, 1, 8, 3, 3, 4, 2, 4]
	line "WildFly" [0, 0, 0, 0, 0, 0, 0, 0]
```

```mermaid
xychart
	title "Session consistency without affinity"
	x-axis "" [1, 2, 3, 4, 5, 6, 7, 8]
	y-axis "Request failures (percentage)"
	line "OpenLiberty" [0, 0, 0, 0, 0, 0, 0, 0]
	line "Payara Micro" [0, 0, 0, 0, 0, 0, 0, 2]
	line "Tomcat" [4, 1, 8, 3, 3, 4, 2, 4]
	line "WildFly" [0, 0, 0, 0, 0, 0, 0, 0]
```

What can we conclude?

For OpenLiberty, Payara, and Tomcat, at least, session affinity is *absolutely* required in order to retain session consistency.

Of the four containers tests, WildFly is the only application server able to maintain perfect consistency, even with multiple concurrent requests for the same session to every server in the cluster.

In the next section, I'll explain how we achieve this, and at what cost.

But what should you do if your application already deploys to one of these other containers, but want the same consistency guarantees as WildFly?

As our friend mentioned above, Spring Session was created to solve this very problem!
If we instrument our application to use Spring Session. we should no longer need to bother outselves with session affinity.

Right?

Using our companion project, we can perform the same test we did above using Spring Session configured to use one of several distributed repository implementations, deployed to any container.
For this run, let's deploy to Tomcat:

Spring Session w/Hazelcast:

```bash
$ ./mvnw verify -pl servlet -Dtest.container=tomcat -Dtest.spring=hazelcast -Dtest.enable-workarounds=true -Dtest.filter=atomic -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

Spring Session w/Infinispan (embedded):

```bash
$ ./mvnw verify -pl servlet -Dtest.container=tomcat -Dtest.spring=infinispan/embedded -Dtest.enable-workarounds=true -Dtest.filter=atomic -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

Spring Session w/Infinispan (remote):

```bash
$ ./mvnw verify -pl servlet -Dtest.container=tomcat -Dtest.spring=infinispan/remote -Dtest.enable-workarounds=true -Dtest.filter=atomic -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

Spring Session w/Redis:

```bash
$ ./mvnw verify -pl servlet -Dtest.container=tomcat -Dtest.spring=redis -Dtest.enable-workarounds=true -Dtest.filter=atomic -Dtest.servers=4 -Dtest.clients=1 -Dtest.requests=100 -Dtest.threads=1 -Dtest.failover-ratio=1.0 -Dtest.verbose=true
```

```mermaid
xychart
	title "Session consistency without affinity using Spring Session"
	x-axis "" [1, 2, 3, 4, 5, 6, 7, 8]
	y-axis "Stale reads (percentage)" 0 --> 100
	line "Hazelcast" [0, 45, 49, 65, 62, 66, 73, 74]
	line "Infinispan embedded" [0, 38, 53, 64, 71, 79, 80, 81]
	line "Infinispan remote" [0, 47, 56, 66, 73, 77, 77, 76]
	line "Redis" [0, 39, 60, 73, 66, 79, 77, 80]
```

```mermaid
xychart
	title "Session consistency without affinity using Spring Session"
	x-axis "" [1, 2, 3, 4, 5, 6, 7, 8]
	y-axis "Stale reads (percentage)" 0 --> 100
	line "Hazelcast" [0, 0, 0, 0, 0, 0, 0, 0]
	line "Infinispan embedded" [0, 0, 0, 0, 0, 0, 0, 0]
	line "Infinispan remote" [0, 0, 0, 0, 1, 1, 2, 1]
	line "Redis" [0, 0, 0, 0, 0, 0, 0, 0]
```

Not quite what we were promised.

On a positive note, even with 8 concurrent requests to the cluster, no session repository caused any request failures, and only the Ininispan server lost any writes.
However, every sesson repository implementation that we tested exhibited the same problem: multiple concurrent requests cannot safely read/write the session from different cluster members.

Next time we will explore Spring Session in more detail, and what you should know before committing to the Spring ecosystem.

*Paul Ferraro*<br>*Software Developer, IBM*<br/>*Clustering lead for WildFly and JBoss Enterprise Application Platform*

[&laquo; Part III: Mutability](Mutability.md) | Next &raquo;
