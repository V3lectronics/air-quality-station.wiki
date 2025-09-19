# Roadmap

```mermaid
flowchart LR

    subgraph Chassis
        direction LR
        J[Public Onshape project] --> K[Onshape 3D model <br> _in progress_] --> L[3D printable chassis] --> M[CNC chassis]

        style J fill:#222222,stroke:#0aad53,color:#ffffff, stroke-width:2px
        style K fill:#222222,stroke:#ad7f0a,color:#ffffff, stroke-width:2px

        style Chassis fill:#2b2b2b, stroke:#00966b
    end


    subgraph Hardware
        direction LR
        A[Select critical components] --> B[Footprints, symbols, <br> 3D models] --> C[Power system <br> _in progress_] --> D[Audio] --> E[GPS&GSM] --> F[LCD] --> G[Camera] --> H[Vibration & flashlight] --> I[Fingerprint scanner]

        style A fill:#222222,stroke:#0aad53,color:#ffffff, stroke-width:2px
        style B fill:#222222,stroke:#0aad53,color:#ffffff, stroke-width:2px
        style C fill:#222222,stroke:#ad7f0a,color:#ffffff, stroke-width:2px
    end


```