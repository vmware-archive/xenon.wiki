# Netty IO Pipelines

Xenon uses [Netty][netty] to implement its HTTP I/O. This document gives a high-level overview of Netty for new developers and describes how the Xenon I/O pipelines are constructed, including support for HTTP/2 and TLS.

[netty]: http://netty.io/

## Netty Overview

Netty is an asynchronous event-driven network application framework for rapid development of high-performance protocol servers and clients. It provides native support for a number of transport services and protocols, most notably WebSockets and HTTP.

At a high level, Netty works by constructing chains of handlers for events, such as the arrival of a new socket message. Individual handlers perform small, well-scoped actions such as TLS protocol negotiation, HTTP/2 protocol upgrade for the connection, HTTP/2 stream aggregation and disaggregation, and HTTP request handling. These handlers are chained together in a Netty handler pipeline to form the complete I/O pipeline.

Netty has good documentation, including a handy [user guide](http://netty.io/wiki/user-guide-for-4.x.html) which covers implementation of some basic event handlers, and [examples](http://netty.io/4.0/xref/overview-summary.html) for new developers. It's worth spending some time with the [HTTP/2 example](https://github.com/netty/netty/tree/4.1/example/src/main/java/io/netty/example/http2/helloworld) in particular to understand Xenon's usage of HTTP/2.

### HTTP/2 and TLS with Netty

Although the [HTTP/2 RFC](https://tools.ietf.org/html/rfc7540#section-3.3) does not require the use of TLS, the RFC does enforce requirements if TLS is in use. Most notably, HTTP/2 requires the use of [ALPN](https://tools.ietf.org/html/rfc7301), application-level protocol negotiation, which is not supported by the JDK even in Java 8. Netty strongly recommends the use of OpenSSL for transport security; Java libraries for ALPN support within the JVM exist, but are significantly slower and have other limitations when compared to OpenSSL.

For a full discussion of the issues and options, see Netty's [wiki discussion](http://netty.io/wiki/requirements-for-4.x.html#transport-security-tls) of the subject.

## Xenon's I/O Pipelines

Xenon has two major I/O pipelines to understand: input, and output. This section provides an overview of each pipeline.

![I/O pipeline graphic](images/netty-pipeline/io-pipeline.jpg)

Xenon service hosts receive HTTP traffic from the outside world via the [NettyHttpListener](https://github.com/vmware/xenon/blob/master/xenon-common/src/main/java/com/vmware/xenon/common/http/netty/NettyHttpListener.java). Based on user configuration, each service host will attempt to start two listeners by default on two separate ports: an unencrypted port (the HTTP listener), and an encrypted port (the HTTPS) listener. Users can also create their own additional port bindings by creating new NettyHttpListener instances before starting the service host -- for example, in scenarios where host-to-host traffic should occur on a different interface than requests from the outside world.

Xenon service hosts send HTTP traffic to the outside world using the [NettyHttpServiceClient](https://github.com/vmware/xenon/blob/master/xenon-common/src/main/java/com/vmware/xenon/common/http/netty/NettyHttpServiceClient.java). The service client performs tasks such as encoding operations for HTTP transport, and wraps one or more [NettyChannelPool](https://github.com/vmware/xenon/blob/master/xenon-common/src/main/java/com/vmware/xenon/common/http/netty/NettyChannelPool.java) structures which map to Netty outbound clients; by default, there is one pool for normal HTTP traffic, one for secure HTTP traffic, and one for HTTP/2 traffic which is used only when connection sharing is explicitly enabled on an operation.

### Input Pipeline

![Input pipeline graphic](images/netty-pipeline/input-pipeline.jpg)

When a NettyHttpListener object is started, it creates a channel listener using the user-specified child channel handler; if no channel listener is specified (the common case), then it creates a new [NettyHttpServerInitializer](https://github.com/vmware/xenon/blob/master/xenon-common/src/main/java/com/vmware/xenon/common/http/netty/NettyHttpServerInitializer.java) with which to initialize the channel.

When the channel is first used, the child handler is called to set up the processing pipeline for incoming requests. The pipeline constructed by the NettyHttpServerInitializer consists of a set of small handlers chained together in the following order:

1. If a Netty SSL context is associated with the HTTP listener, then a handler is constructed from the SSL context object and inserted into the pipeline; this handler performs the SSL handshake with the remote caller as specified by the SSL context and decrypts the encrypted payload in the message. For details, see the JavaDoc for [SslHandler](https://netty.io/4.1/api/io/netty/handler/ssl/SslHandler.html).
2. An HTTP server codec is inserted into the pipeline to decode the bytes from the payload into HTTP content objects. For details, see the JavaDoc for [HttpServerCodec](https://netty.io/4.1/api/io/netty/handler/codec/http/HttpServerCodec.html).
3. If no Netty SSL context is associated with the HTTP listener, then an HTTP-to-HTTP/2 upgrade codec is inserted into the pipeline. This handler will attempt to upgrade the connection protocol to HTTP/2 if the client supports it, and, if upgrade occurs, will insert an HTTP/2 handler into the pipeline which will demux HTTP/2 operations into their component HTTP operations and the associated HTTP/2 streams to which the writes occurred. For details, see the JavaDocs for [UpgradeCodecFactory](https://netty.io/4.1/api/io/netty/handler/codec/http/HttpServerUpgradeHandler.UpgradeCodecFactory.html) and [HttpToHttp2ConnectionHandler](https://netty.io/4.1/api/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.html).
4. An HTTP aggregator handler is inserted into the pipeline which aggregates HTTP messages into full HTTP requests by handling chunking. For details, see the JavaDoc for [HttpObjectAggregator](https://netty.io/4.1/api/io/netty/handler/codec/http/HttpObjectAggregator.html).
5. A WebSocket request handler is inserted into the pipeline to handle WebSocket messages (which don't conform to HTTP protocol) or to handle upgrades to the WebSocket protocol.
6. A Netty HTTP client request handler is inserted into the pipeline to handle standard REST API calls to Xenon services. This handler translates HTTP operations into Xenon Operation objects which can then be dispatched to services running in the context of the local ServiceHost.
