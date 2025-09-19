# Roadmap

```mermaid
flowchart LR

    subgraph Hardware
        direction LR
        A[Select critical components] --> B[Add footprints, symbols, <br> 3D models] --> C[Power system <br> _in progress_] --> D[Audio] --> E[GPS&GSM] --> F[LCD] --> G[Camera] --> H[Vibration & flashlight] --> I[Fingerprint scanner]

        style A fill:#222222,stroke:#0aad53,color:#ffffff
        style B fill:#222222,stroke:#0aad53,color:#ffffff
        style C fill:#222222,stroke:#ad7f0a,color:#ffffff
        style Hardware fill:#1c1c1c,stroke:#0aad53
    end

    subgraph Chassis
        direction LR
        J[Onshape 3D model <br> _in progress_] --> K[3D printable chassis option] --> L[CNC chassis options]

        style J fill:#222222,stroke:#ad7f0a,color:#ffffff
        style Chassis fill:#1c1c1c,stroke:#00966b
    end

    subgraph AtlasOS
        direction LR
        M[todo <br> _in progress_] --> N[x] --> O[y]

        style M fill:#222222,stroke:#ad7f0a,color:#ffffff
        style AtlasOS fill:#1c1c1c,stroke:#008c96
    end

    subgraph Meta-SPIRIT
        direction LR
        P[todo <br> _in progress_] --> R[z] --> S[a]

        style P fill:#222222,stroke:#ad7f0a,color:#ffffff
        style Meta-SPIRIT fill:#1c1c1c,stroke:#008c96
    end

```