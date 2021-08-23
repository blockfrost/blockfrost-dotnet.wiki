We are trying to give developers and system administrators the best tools to develop on Cardano using the blockfrost API.

| Document                      | Details                                                   | Status                     |
|-------------------------------|-----------------------------------------------------------|----------------------------|
| [Services](./Services)     | Documents the service architecture | WIP |
| [Models](./Models)         | Documents the models architecture | WIP |
| [Extensions](./Extensions) | Documents the extensions architecture | WIP |
| [Template](./Template)     | A template for documenting design for a technical problem | Archived |

### Non-Goals

* We are not a serialization library for the Cardano blockchain. Our models support serialization to and from JSON through `System.Text.Json` and are comliant with the [blockfrost OpenApi Specification][link-oas].

## Proposed Design

We try to build a testable, maintainable and extensible SDK and follow IoC.principles wherever possible.

### System Architecture

See the design documents for [Services](#), [Models](#), [Extensions](#)

### Interface/API Definitions

See the design documents for [Services](#)

### Data Model

See the design documents for [Models](#)

[link-oas]:https://docs.blockfrost.io/
