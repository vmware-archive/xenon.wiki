# Stateful Service Request Processing Pipeline

This is the true story of how Xenon dispatches an operation to a stateful service.

## Netty HTTP I/O processing

The first code which runs when a client sends a request to a Xenon host is the Netty HTTP server pipeline. This pipeline takes incoming HTTP or HTTP/2 requests, possibly SSL-encrypted, decodes them into full HTTP request objects, and passes them to the NettyHttpClientRequestHandler, which allocates Xenon operation objects representing the requests and passes along the operation to the service host for dispatch to a service.

For a full overview of the Netty server pipeline, see the [Netty input pipeline overview](Netty-Pipeline#input-pipeline).

## Service Host Request Processing

The entry point for request processing in the service host is the handleRequest method. This method takes a request and an optional service instance and, after some basic validation of the operation, dispatches the operation for processing. Operation processing occurs in three general phases: authorization and authentication validation; operation queueing and forwarding; and operation dispatch to the owner service.

Because of the heavily asynchronous nature of Xenon operations -- much of the work is done in completion handlers (both associated with the operation and otherwise) -- these code paths aren't always linear, and don't always run in the same thread context. The subsection overviews attempt to call out locations where thread contexts might change.

Note that this portion of the pipeline is shared fully between stateful and stateless services, although some portions are unreachable for stateless services (e.g. owner selection).

### Authentication and Authorization

Xenon has native support for authentication and authorization, modeled internally as services. If authentication is enabled, then operations must execute in the context of a known user; if authorization is enabled, then the user in question must have the necessary access rights to perform an action on a Xenon service.

For a full discussion of Xenon's authentication and authorization model and features, see the [wiki page](Authentication-and-Authorization-Design).

#### Authentication

When an operation arrives at a host on which authentication is enabled, then the host attempts to get and verify the authentication context for the operation. If the operation object already has an authentication context set, then the operation is passed through to the authorization subsystem on the understanding that the operation has already been processed by an authentication authority internal to the host and then resubmitted for processing; this is the code path by which operations are handled after being dispatched to the authentication service for processing, for example.

Otherwise, the auth context for the operation is set based on information in the operation. Xenon supports two basic authentication providers: the in-built basic authentication support, which is used if no other authentication provider is configured, or a custom authentication service which allows requests to be forwarded to a separate, external authentication provider. In both cases, an authentication service exists and is associated with the host; the authentication service receives operations and sets the authentication context, with subsequent operation processing triggered using a nested completion on the operation.

When operation processing completes, then the operation proceeds under the authentication context with which it has been populated or, if no context was populated and the operation was not failed by the authentication service, under the guest user context.

#### Authorization

Authorization verifies that an operation on a service is permitted by the RBAC permissions associated with the operation, the target service, the user, and the user's role. Once the authentication context of the operation has been set, the user's authorization context can be computed.

If the service host has an associated authorization service, then the operation is passed to the service for processing, with subsequent operation processing triggered via a nested completion on the operation. In the case of authorization, processing entails only the computation of the authorization context for the operation; enforcement is done later, immediately before the operation is processed by the target service.

### Non-Security Policy Application

Once the authentication and authorization contexts for an operation have been determined, control transfers to the handleRequestWithAuthContext method. This method provides the bulk of the operation processing logic associated with the service host: rate limiting policy is applied to the operation; operations are queued in the face of service unavailability (via PAUSED or STOPPED state); requests to owner selected services are forwarded to the host which owns the target service; authorization permissions are applied to the operation; and, finally, the operation is passed to the target service for processing (queueing or immediate dispatch).

#### Rate Limiting

Xenon allows service authors to create rate limiting policies on a per-caller basis (technically, on a per-subject basis based on the claims computed as part of the operation's authentication context). Rate limiting policy is applied only for remote operations (e.g. not for operations dispatched from within the same service host), and only for operations which are not from replication and are not forwarded from another host. The rate limit is tracked as a service statistic, available externally by doing an HTTP GET on the /stats URI for the associated service.

Rate limiting policy allows callers to pause processing (which causes Netty to throttle the channel associated with the operation), or to fail the operation outright.

#### Service Availability

Operations can only be dispatched to services which have been instantiated and attached to the service host, and which are in AVAILABLE state. Services can be in states other than AVAILABLE during service start-up, or more commonly when the ON_DEMAND_LOAD option is enabled for the service. On-demand load services become PAUSED or STOPPED due to memory pressure, and in these cases operations must be queued until the service has become available. For a full explanation of on-demand load services, see the [service memory management](serviceMemoryManagement) wiki page.

In the event that the service is not in AVAILABLE state when the operation is received, the system will attempt to resume the target service if it is PAUSED state; then, if the service is not in AVAILABLE state, the operation will be added to a queue associated with the service to be processed when the service reaches AVAILABLE state, with further operation processing triggered via a nested completion on the operation.

#### Operation Forwarding

Operations on services which specify the OWNER_SELECTION option are processed only on the owner node. When such an operation is received, the service host computes the owner node based on its view of the node group and forwards the operation to the owner node; the nested completion handler on the select owner operation performs all subsequent operation processing, in both the forwarding case -- e.g. where the document owner is another node in the group -- and in the local case.

For an overview of the OWNER_SELECTION option and its usage, see the leader election [wiki page](Leader-Election-And-Replication-Design). For a detailed description of the owner selection process, see the node selector service [wiki page](NodeSelectorService).

#### Authorization Policy Application

In order to make a decision about whether a given operation is permitted, it's necessary to know the full authorization context for the operation, including the authentication context (the identity of the caller); the operation itself (identified by its REST verb); and the target service of the operation. This last piece is not known when the authentication context is computed, so application of authorization policy is not performed until immediately before the service handler is invoked.

#### Service Handler Invocation

Once the above steps have been performed, the service handler(s) can be invoked. A host provides two notifications to a service: first, a request to add the operation to the service's internal processing queue; and, second, a callout to handle the request immediately in the event that the service rejects the queue operation.

## Stateful Service Request Processing

[To be completed]