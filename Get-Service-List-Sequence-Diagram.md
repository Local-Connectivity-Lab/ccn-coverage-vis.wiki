High-level sequence diagram for finding service list:

```mermaid
sequenceDiagram
    actor User
    participant CoverageApp
    participant AddressResolver
    participant AllConnect
    User->>CoverageApp: Enter address
    CoverageApp->>AddressResolver: Resolve address to a formal address structure with required params
    AddressResolver->>CoverageApp: Structured params for address
    CoverageApp->>AllConnect: Get the plans for this address (using URL)
    AllConnect->>CoverageApp: List of plans, ordered by cheapest first
    CoverageApp->>User: Present plans for specified address
```

> Using http://mermaid.js.org/syntax/sequenceDiagram.html