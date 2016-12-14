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
