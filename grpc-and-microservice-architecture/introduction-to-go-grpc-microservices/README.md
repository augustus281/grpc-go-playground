# INTRODUCTION TO GO GRPC MICROSERVICES

gRPC is an open source remote procedure call framework, initially developed by Google in 2015, that helps you to connect services with built-in support for load balancing, tracing, fault tolerance, and security. The main advantage of this framework comes from being able to generate server and client stubs (i.e., objects on the client side that implement the same methods as the service) for multiple languages that can be used both in consumer projects to call remote service methods and in server projects to define business logic behind those service methods.

Microservice architecture is a form of service-oriented architecture that defines applications as loosely coupled, fine-grained services that can be implemented, deployed, and scaled independently.

## Benefits of gRPC microservices

### 1. Performance

gRPC provides better performance and security than other protocols, such as REST with JSON or XML communication, as it `uses protocol buffers`, and `HTTP/2 over TLS` is straightforward. Protocol buffers, also known as Protobuf, are language- and platformneutral mechanisms for serializing structural data. This mechanism empowers gRPC to quickly serialize messages into small and compact
messages on both the server and client sides. In the same way, HTTP/2 enables the performance with server-side push, multiplexing, and header compression

### 2. Code generation and interoperability

In a microservices architecture, sharing request and response models between services such as a checkout service and a payment service may seem convenient, but it is considered a poor practice. Shared models introduce tight coupling between services, especially when different programming languages are used. This often results in incorrect abstractions that make services harder to evolve independently. As stated by Sandi Metz, a small amount of duplication is far less costly than maintaining a wrong abstraction. Therefore, duplicating request and response models within each service is usually a safer and more maintainable approach.

A more effective alternative to model sharing is to use gRPC. With gRPC, service contracts are defined using Protocol Buffers (Protobuf), which act as an Interface Definition Language (IDL) and are independent of any programming language. Instead of sharing source code or libraries, services depend on generated client and server stubs derived from these Protobuf definitions. This allows each service to be implemented in any language while still communicating through a strongly typed and well-defined contract.

gRPC supports a wide range of platforms and languages, including Go, Java, Python, JavaScript, C#, and Ruby. Its Protobuf binary wire format is optimized for high-performance inter-service communication, making it suitable for performance-critical systems. Once message definitions and service methods are declared in .proto files, gRPC tooling can automatically generate language-specific implementations, providing ready-to-use client SDKs and server stubs.

By defining both business objects and service interfaces in Protobuf, teams can avoid tight coupling, reduce duplication-related risks, and allow services to evolve independently. Consumers only need to initialize a generated gRPC client to call service methods, regardless of the language used on the server side. This approach leads to clearer service boundaries, better scalability, and more maintainable microservice systems.

### 3. Fault tolerance

Fault tolerance is a system’s ability to continue operating despite system failures. An idempotent operation has no additional effect, even if called more than once. Idempotency is key to a successful fault-tolerant environment since you need to be sure that, once you retry an operation with the same parameters in case of failure or not having an expected state, it doesn’t change the content of the actual resource. For example, we may want to retry a user delete operation in case of a network failure on response. If the operation returns the same result even if you call it more than once, we say this operation is _idempotent_. 

If an operation is not a good fit for an idempotency use case, you must provide proper validation errors in a response message that helps you know when to stop the retry operation. Once you guarantee this idempotency or proper validation, it is just a definition of the retry policy on the gRPC side. Fault tolerance also focuses on topics such as rate limiting, circuit breakers, and fault injection.

### 4. Security

In most systems, you may need a security layer to protect your product against unverified sources. gRPC encourages HTTP/2 over SSL/TLS to authenticate and encrypt data exchanged between the client and server. More specifically, you can easily set that authentication system up using SSL/TLS, ALTS (Application Layer Transport Security), or a token-based authentication system

### 5. Streaming

Sometimes you may need to divide response data into several chunks in a paginated way that reduces bandwidth and returns them to the user quickly. Moreover, if users are only interested in specific pages, it is not meaningful to return all the data simultaneously. In gRPC, in addition to pagination, you can also stream this data to the consumer instead of forcing the user to do pagination to get the data iteratively. Streaming doesn’t necessarily have to be on the server side; it can also be on the client side or both sides simultaneously, called bidirectional streaming. In a typical streaming use case, you open the connection once, and the data is streamed through this
opened connection. You will see different kinds of streaming use cases in this book, particularly in chapter 5, when we implement a complete application. 

## REST vs. RPC

REST (Representational State Transfer) is a widely used approach for building microservices, but gRPC becomes a strong alternative when systems have strict requirements such as low latency, high performance, and multi-language support. REST typically relies on HTTP 1.x and exchanges data using human-readable formats like JSON or XML. In contrast, gRPC follows a Remote Procedure Call (RPC) model and uses Protocol Buffers’ binary format over HTTP/2. Although REST can technically run on HTTP/2 with custom implementations, HTTP/2 support is a built-in feature of gRPC.

Because gRPC is natively built on HTTP/2, it supports advanced communication patterns such as unary calls, client-side streaming, server-side streaming, and bidirectional streaming. These capabilities enable high-speed, efficient communication between services. In comparison, REST services using default configurations often require multiple request–response cycles, which can introduce additional latency and negatively impact system performance.

Despite its performance benefits, gRPC is not always the best choice. REST has broader compatibility, especially with web browsers, where native gRPC support is limited. To use gRPC in browser-based applications, an additional proxy layer such as gRPC-Web is often required. This extra complexity can make REST a more practical option for frontend-facing APIs.

From a usability perspective, REST offers advantages in readability and flexibility because JSON and XML payloads are easy to inspect and modify. Changes to REST requests can often be made without strict validation if business rules allow. gRPC, on the other hand, enforces stricter contracts through Protobuf schemas, meaning changes must follow defined compatibility rules. While this adds discipline and safety, it also reduces flexibility.

Another key advantage of gRPC is its built-in support for client and server stub generation. Service contracts defined in Protobuf can automatically produce SDKs for multiple languages, whereas REST typically requires additional tools such as Swagger or OpenAPI code generators. This difference becomes increasingly important as systems grow and need to support many services and maintain multiple client SDKs simultaneously.

## When to Use gRPC

When strict browser compatibility is required, REST is usually the better choice because native browser support for gRPC is limited. Using gRPC directly in such cases often requires introducing an additional translation layer between HTTP/2 and HTTP/1, which adds complexity. However, gRPC can still be effectively used for internal service-to-service communication, while a gRPC load balancer or gateway can be placed in front of the service pool to expose REST-compatible APIs to external consumers. This approach allows organizations to benefit from gRPC internally while maintaining REST accessibility for public APIs.

Another alternative for bridging REST and gRPC is Twirp, an RPC framework built on Protocol Buffers. Twirp enables gRPC-like services to be accessed through REST-style endpoints using JSON payloads, making it easier to integrate with systems that require HTTP/1 and browser compatibility. This hybrid approach allows teams to keep Protobuf-based service definitions while offering more accessible REST interfaces.

RPC is particularly well suited for polyglot environments, where services are written in multiple programming languages. Client stub generation makes it easy for a service written in one language, such as Python, to communicate with another service written in Java. The same mechanism can be used to generate SDKs for external consumers. Additionally, changes to service definitions are quickly detected, as client-side tests will fail when contracts change, providing a strong verification mechanism for microservice communication.

Despite its advantages, gRPC may not be ideal for very simple systems with only one or two services, as maintaining Protobuf files and service definitions can be challenging, especially for teams with limited experience. It is generally acceptable to use gRPC for internal communication, but exposing gRPC interfaces directly to customers may not be suitable unless supported SDKs are provided. If SDK maintenance is not feasible, service definitions should be shared with consumers along with clear guidance on how to interact with the gRPC APIs.