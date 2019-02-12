# API Client Tools at Google: Project Ideas

We make open source tools that make API consumption easy by using standard API description formats to produce client libraries, sample code, and CLIs in a variety of languages (Java, Go, C#, Python, Ruby, Node, and PHP, with C++ and Kotlin coming soon).

As much as we'd like, we can't provide every developer using every language with the kind of shrink-wrapped experience that we'd like! So we work with standard API formats and have standardized our own practices to make it easier for contributors anywhere to make great API consumption experiences for users of any idiom in any language. We're especially interested in projects that build on the [Protocol Buffers Language](https://developers.google.com/protocol-buffers/) for describing APIs.

Here are some ideas for projects that we'd like to sponsor.

---
### Generate better API experiences: API client libraries, sample code, CLIs, documentation.

Build Protocol Buffer Compiler (protoc) plugins that generate API client libraries that call gRPC APIs published by Google and other API providers from programming languages that we don’t yet support. Swift, Dart, Elixir, and Rust are languages that we’ve discussed, but others could be equally interesting. Interesting plugins could do any of the following:

1. Generate a client library on existing gRPC support (medium).
1. Generate a client library on a new gRPC client implementations (hard). 
1. Generate sample code that calls an API, perhaps with an existing client library (medium).
1. Generate a command-line interface to an API (hard).
1. Generate API documentation (easy). 

This work could be done in new repositories or in coordination with existing projects such as [gRPC-Swift](https://github.com/grpc/grpc-swift) and [gRPC-Dart](https://github.com/grpc/grpc-dart) or any of the GAPIC (Generated API Client) generators in the [GoogleAPIs organization on GitHub](https://github.com/googleapis).

* **Expected Outcomes:** Tools that simplify consumption of gRPC APIs in new languages.
* **Skills Desired:** Programming languages, networking, documentation.
* **Mentors:** [Tim Burks](https://github.com/timburks), [Noah Dietz](https://github.com/noahdietz)
* **Difficulty:** Easy to Hard (see above)
---
### Prototype and implement better API client libraries.

Rethink the API client experience in your favorite language by refactoring a generated client library into a form that is more idiomatic and usable. This might include improving the generated code for representing Protocol Buffer messages or implementing an alternate pattern for making asynchronous networked API calls (e.g. futures). Possible projects:

1. Design an improved surface and demonstrate it to team members (easy).
1. Modify an existing client generator to produce the improved surface (hard).

* **Expected Outcomes:** More usable API client libraries
* **Skills Desired:** Programming languages, design patterns.
* **Mentors:** [Tim Burks](https://github.com/timburks), [Noah Dietz](https://github.com/noahdietz)
* **Difficulty:** Easy to Hard (see above)
---
### Build tools that bridge OpenAPI and gRPC.

The OpenAPI Specification is a popular way to describe REST APIs. With gRPC’s [HTTP/JSON Transcoding](https://github.com/grpc-ecosystem/grpc-httpjson-transcoding), every gRPC API can be offered as a REST API via a proxy. 

1. Generate OpenAPI descriptions for these transcoded gRPC APIs (easy).
1. Build a checker that takes an OpenAPI description and determines whether or not it can be provided as a transcoded gRPC API (medium).
1. If a transcoded representation is possible, automatically create a Protocol Buffer specification of the associated gRPC API (hard).

* **Expected Outcomes:** Tools that make it easy to implement REST APIs with gRPC.
* **Skills Desired:**  Programming languages, networking, analysis.
* **Mentors:** [Tim Burks](https://github.com/timburks), [Noah Dietz](https://github.com/noahdietz)
* **Difficulty:** Easy to Hard (see above)
---
