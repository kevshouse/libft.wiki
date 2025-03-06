# Welcome to the libft wiki!

```mermaid
---
config:
    layout: elk
    elk:
        mergeEdges: false
        nodePlacementStrategy: LINEAR_SEGMENTS
        theme: dark
---
graph TD
    %% Core Building Blocks
    A[memset] --> B[bzero]
    A --> C[memcpy]
    D[strlen]

    %% Intermediate Functions
    C --> E[strlcpy]
    D --> E
    C --> F[strlcat]
    D --> F
    D --> G[strdup]
    C --> G
    A --> H[calloc]

    %% Higher-Level Functions
    D --> I[atoi]
    D --> J[strchr]
    C --> K[strncmp]

    %% Styling
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#bbf,stroke:#333,stroke-width:2px
    style G fill:#bbf,stroke:#333,stroke-width:2px
    style H fill:#bbf,stroke:#333,stroke-width:2px
    style I fill:#f96,stroke:#333,stroke-width:2px
    style J fill:#f96,stroke:#333,stroke-width:2px
    style K fill:#f96,stroke:#333,stroke-width:2px
    %% Legend Subgraph with Styling
    subgraph Legend [Diagram Key]
        direction TB
        L0["Core Building Blocks"]:::core
        style L0 fill:#f9f,stroke:#333,stroke-width:0px
        L1["Intermediate Functions"]:::intermediate
        style L1 fill:#bbf,stroke:#333,stroke-width:0px
        L2["Higher-Level Functions"]:::higher
        style L2 fill:#f96,stroke:#333,stroke-width:0px
    end

    style Legend fill:#f9f9f9,stroke:#333,stroke-width:0px,color:#333
```