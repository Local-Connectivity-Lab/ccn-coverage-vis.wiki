From http://mermaid.js.org/syntax/sequenceDiagram.html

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


Old sample:
```mermaid
sequenceDiagram
    Alice->>Bob: Hello Bob, how are you ?
    Bob->>Alice: Fine, thank you. And you?
    create participant Carl
    Alice->>Carl: Hi Carl!
    create actor D as Donald
    Carl->>D: Hi!
    destroy Carl
    Alice-xCarl: We are too many
    destroy Bob
    Bob->>Alice: I agree
```