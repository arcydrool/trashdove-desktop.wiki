Scan Interaction
```mermaid
sequenceDiagram
        actor Alice
        Alice->>Trashdove: Scan folder
        Trashdove->>Alice: What folder?
        Alice->>Trashdove: This folder
        Trashdove->>Media: List files
        Trashdove->>Alice: Is it yours? Is it Secret? Anything else?
        Media->>Trashdove: File List
        Trashdove->>Trashdove: Store File Info
        Alice->>Trashdove: Description
        Trashdove->>Trashdove: Apply metadata to files
        Media->Trashdove: End File List
        Trashdove->>Alice: Success
```