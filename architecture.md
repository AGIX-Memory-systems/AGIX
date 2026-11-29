# AGIX Architecture Intra_Stage-1
```mermaid
    flowchart TD
        A["main.cpp"] --> B["Text Input"]
        B --> C["textCortex.hpp"]
        C --> D["Embedding.cpp"]

        D --> E[("MongoDB Memories")]
        D --> F["Query Embedding"]

        F --> G["query_store.hpp"]
        F --> H["vector_search.hpp"]

        G --> I[("MongoDB Queries")]

        H --> J[("MongoDB Memories")]
        J --> K["Retrieve Top n Memories"]
```
