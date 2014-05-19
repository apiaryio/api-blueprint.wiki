![API Blueprint](https://raw.githubusercontent.com/apiaryio/api-blueprint/gh-pages/assets/logo_apiblueprint.png)

--- 

> **NOTE:** The order of items in this document is arbitrary without any emphasis on priorities.

---

- **1. Resource Relations** (A)

    Expressing relations between resources. 

    - **1. Embedded Resources**

        Relation for a resource embedded inside another resource (one or many).

        - _Status:_ Planned [Issue #29][]

    - **2. Related Actions**

        Syntax for actions related to a resource.

        - _Status:_ Planned [Issue #88][]

- **2. DRY** (A)

    Minimize redundancy in blueprint files. 

    - **1. Embedded Resources**

        Reuse of the embedded resource assets within an embedder resource assets.

        - _Status:_ Planned [Issue #29][]

    - **2. Multiple Blueprint Files**

        Allow split a blueprint into multiple reusable parts.

        - _Status:_ Planned [Issue #8][]

    - **3. External Assets**

        Allow the use of references (URLs) to external assets instead of specifying payload body examples.

        - _Status:_ Planned [Issue #20][]

    - **4. Reusable Blueprint Sections**

        Enable "define once & reuse many" for blueprint sections.

        - _Status:_ In progress [Issue #47][] – "Traits"

- **3. Action-specific URI Query Parameters** (A)

    URI Query Parameters might be relevant only to some actions.

    - _Status:_
        - _API Blueprint:_ Implemented [Issue #40][]
        - _Apiary.io:_ Partially implemented (pending bug fixes)

    > *NOTE:* Pending Specification Update [Issue #79][]

- **4. Transaction Examples with URI Parameters Values** (A)

    Transaction examples might include example values of URI Parameters.

    - _Status:_ "By description" Implemented. Dedicated Syntax Planned [Issue #58][]

- **5. Description of Message-body Attributes**

    Description of message-body attributes similar to URI Parameters

    - _Status:_ In progress [Issue #25][]

- **6. API Blueprint Authoring** (A)

    Formal API consistency verification using an automated contract checking tool.

    - _Status:_ Planned – Apiary is building an open sourced imperative contract checking tool.

- **7. Arbitrary Metadata**

    "Tag" blueprint sections with arbitrary, tool-specific, metadata.

    - _Status:_ In progress [Issue #47][] – "Traits"

- **8. Improved Testing Support**

    Scenarios and background task for testing. Resolve Ambiguous transactions.

    - _Status:_ Planned [Issue #21][]

- **9. Explicit Authentication Support**

    Facilitate authentication handling.

    - _Status:_ In progress [Issue #47][] – "Traits"

- **10. Explicit Versioning Support**

    Facilitate versioning handling.

    - _Status:_ Evaluating (URI-space vs. HTTP Headers vs. Content-negotiation)

- **11. Explicit Content-negotitation Support**

    Facilitate content-negotiation, media-type bound transaction examples.

    - _Status:_ Evaluating, Partially Implemented (transaction examples)

- **12. Improve Documentation**

    Improve overall API Blueprint documentation & API-design related resources.

    - **1. On-boarding Documentation**

        Simplify & improve API Blueprint tutorial

        - _Status:_ Planned

    - **2. Examples**

        Provide better API Blueprint examples. 

        - _Status:_ Planned

    - **3. Blueprints Catalog**

        List of real world, open sourced blueprints.

        - _Status:_ Evaluating         
    
    - **4. Common Blueprint Patterns Library**

        Library of common API design patterns solved in API Blueprint (e.g. collection, authentication, pagination)

        - _Status:_ Planned

- **13. URI Templates**

    Facilitate the use of URI Templates. 

    - _Status:_ In Progress [Issue #78][]

[Issue #8]: https://github.com/apiaryio/api-blueprint/issues/8
[Issue #20]: https://github.com/apiaryio/api-blueprint/issues/20
[Issue #21]: https://github.com/apiaryio/api-blueprint/issues/21
[Issue #25]: https://github.com/apiaryio/api-blueprint/issues/25
[Issue #29]: https://github.com/apiaryio/api-blueprint/issues/29#issuecomment-43457210
[Issue #40]: https://github.com/apiaryio/api-blueprint/issues/40#issuecomment-39554781
[Issue #47]: https://github.com/apiaryio/api-blueprint/issues/47
[Issue #58]: https://github.com/apiaryio/api-blueprint/issues/58#issuecomment-34958639
[Issue #78]: https://github.com/apiaryio/api-blueprint/issues/78
[Issue #79]: https://github.com/apiaryio/api-blueprint/issues/79
[Issue #88]: https://github.com/apiaryio/api-blueprint/issues/88
