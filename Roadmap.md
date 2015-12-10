# Language Roadmap
This article represents conceptual future plans for the API Blueprint language.

## Objective
The goal is for API Blueprint to be high level API description language.
Simple and accessible. Focused primarily on the semantics of API's application
domain, data modeling and relations. Offering high reusability through the
[MSON][] syntax and modularity.

API Blueprint must avoid forcing user to to a particular design principle
(architectural style). It should – however – radically simplify the design of
Hypermedia (REST) and HTTP-based APIs.

The API Blueprint should be protocol, architectural style and media type
agnostic. API Blueprint files should not - by default – contain message
payloads and other API description assets (JSON, XML, JSON Schema blobs).

[MSON]: https://github.com/apiaryio/mson

## Features
Prioritized list of core features to be developed:

1. [Response based on parameter values][58]
1. [Affording Actions][288]
1. [Authentication][11]
1. [MSON Parameters and Headers][286]
1. [Multiple files – modularity][8]
1. [External Assets][20]
1. [State machine description][290]
1. [Hypermedia media types][291]
1. [Abstract protocol layer][289]
1. [Scenarios & Testing][21]

This list includes only the most conceptual – core – features of API Blueprint.
Too see the complete list check the GitHub [issues][features].

[8]: https://github.com/apiaryio/api-blueprint/issues/8
[11]: https://github.com/apiaryio/api-blueprint/issues/11
[20]: https://github.com/apiaryio/api-blueprint/issues/20
[21]: https://github.com/apiaryio/api-blueprint/issues/21
[58]: https://github.com/apiaryio/api-blueprint/issues/58
[286]: https://github.com/apiaryio/api-blueprint/issues/286
[288]: https://github.com/apiaryio/api-blueprint/issues/288
[289]: https://github.com/apiaryio/api-blueprint/issues/289
[290]: https://github.com/apiaryio/api-blueprint/issues/290
[291]: https://github.com/apiaryio/api-blueprint/issues/291

## Search
Use the following links to quickly access:

- **Everything**: [All language-related issues][everything]

- **Features**: [All features][features]

- **Ideas**: [Submitted ideas][ideas]

- **RFCs**: [Ideas being scoped-out and developed into proposals][rfcs]

- **Specification**: [RFC proposals being implemented into the specification][specification]

- **Being implemented**: [Specification being implemented in the parser stack][implementation]

[everything]: https://github.com/apiaryio/api-blueprint/labels/scope%20%281%29%3A%20Language
[features]: https://github.com/apiaryio/api-blueprint/issues?q=is%3Aopen+label%3A%22scope+%281%29%3A+Language%22+label%3A%22type+%282%29%3A+Feature%22+
[ideas]: https://github.com/apiaryio/api-blueprint/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22scope+(1)%3A+Language%22+label%3A%22status+(1)%3A+Idea%22+
[rfcs]: https://github.com/apiaryio/api-blueprint/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22scope+(1)%3A+Language%22+label%3A%22status+(2)%3A+RFC%22+
[implementation]: https://github.com/apiaryio/api-blueprint/labels/status%20%284%29%3A%20Parser%20Implementation
[specification]: https://github.com/apiaryio/api-blueprint/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22scope+(1)%3A+Language%22+label%3A%22status+(3)%3A+Spec+Implementation%22+

---
