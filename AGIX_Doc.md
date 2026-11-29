# AGIX


## Introduction

AGIX

AGIX is an AI model with more complex memory structure. Rather than being an AI model which does training & learning, Storing knowledge(weights), Memory. AGIX let the system to undergo different process of information processing (let the data goes through different stages of memory structures + retrievals) - Which will lead to the system to be more intelligent and make it capable for learning itself rather than relying highly on human driven training sessions (Inspired from the human brain). Rather than treating information as temporary input, AGIX aims to establish a persistent memory architecture that can retain and retrieve information across different interactions.

<mark>In conventional AI model, individual neurons are interconnected to form neural network. However, AGIX follows a different architectural approach: It uses trained neural networks as processing components (nodes) to encode and store information, contributing to a collective memory that flow through the memory system to form interconnected groups of memories called assemblies (gears that trigger when relevant information is requested - a form of memory retrieval).
</mark>

## Project vision

The long-term vision of AGIX is to create an Intelligent system that can go beyond domain specific tasks.

Currently the system aims to supports:

- Persistent memory storage.
- Semantic understanding of textual information.
- Context-aware information retrieval.
- Visual information processing.
- Multimodal memory representation.
- Similarity-based memory retrieval.
- Integration with future intelligent reasoning systems.
AGIX is intended to evolve into a foundation for more advanced AGI (artificial general intelligence) model.


## CURRENT\_STAGE


## 3.Core Architecture

AGIX follows a modular architecture in which different components are responsible for specific operations.

The primary architecture consists of:

1.Core C++ system.

2.Text embedding pipeline.

3.Visual processing pipeline.

4.Persistent memory storage.

5.Semantic and vector-based retrieval.


### 3.1 Core C++ system

C++ serves as the primary development language and controls the central memory-system operations.

Its responsibilities include:

- Managing the core application workflow.
- Coordinating embedding generation.
- Communicating with the database.
- Managing memory insertion and retrieval.
- Integrating external processing components.
C++ is intended to remain the central control layer of AGIX.


### 3.2 Text Processing Pipeline

AGIX currently uses the BAAI BGE Large English v1.5 embedding model for text representation.

The model converts textual information into numerical vectors that represent semantic characteristics of the input.

Current technical configuration:

Model: BAAI/bge-large-en-v1.5

Runtime: ONNX Runtime

Tokenization: tokenizers-cpp

Embedding dimensions: 1024

Vector normalization: L2 normalization

Pooling: CLS pooling

Processing workflow

Receive textual input.

Tokenize the text.

Generate input IDs and attention masks.

Pass the inputs to the ONNX model.

Extract the contextual representation.

Apply CLS pooling.

Normalize the resulting embedding.

Pass the embedding to the memory-storage component.

The resulting vector provides a numerical representation suitable for semantic similarity operations.


### 3.3 Visual Processing Pipeline

The visual processing pipeline is currently under development and exploration.

The objective is to extend AGIX beyond text-based memory and allow it to process different types of visual information.

The proposed architecture uses Python for image processing and visual embedding generation, while C++ remains responsible for core system operations and database communication.

Technologies under consideration

OpenCV for image processing.

Python for visual-processing operations.

FastAPI for communication between Python and C++.

CLIP for image and text representations.

MongoDB Atlas for visual memory storage.

Visual embedding generation

The proposed visual encoder is CLIP ViT-B/32.

CLIP provides a shared embedding space for compatible image and text encoders.

This enables the possibility of:

Image-to-image retrieval.

Text-to-image retrieval.

Similarity-based visual memory retrieval.

The proposed CLIP representation uses 512-dimensional embeddings.

Important architectural distinction: BGE and CLIP operate in different embedding spaces. Their vectors should not be directly compared. AGIX will maintain separate embedding representations and appropriate indexes for each modality.


## 4. Memory Architecture

Memory is one of the central components of AGIX.

The objective is to store information in a persistent format that allows it to be retrieved and used in subsequent operations.

The memory architecture is being developed around three primary operations:


### 4.1 Memory Encoding

Incoming information is processed and converted into numerical representations using the appropriate embedding model.


### 4.2 Memory Storage

Generated embeddings and their associated information are stored in MongoDB Atlas.

The database provides persistent storage for memory records.


### 4.3 Memory Retrieval

The intended retrieval architecture uses semantic similarity and vector search to identify memories relevant to a given query.

This component is planned to evolve alongside the embedding and storage pipelines.


## 5. Database Architecture

AGIX uses MongoDB Atlas as its cloud database.

The MongoDB C++ driver provides communication between the C++ application and the database.

The database is intended to maintain separate memory representations for different modalities.

Proposed collection structure


| Collection | Purpose |
| --- | --- |
| memories | Text-based memory records |
| visual\_memories | Image-based memory records |

Text memory representation

A text memory record is designed to contain:

- Original text.
- Embedding vector.
- Embedding model information.
- Memory type.
- Importance metadata.
- Additional identifying information.
Visual memory representation

The proposed visual memory record may contain:

- Image reference or storage path.
- Visual embedding.
- Embedding model.
- Embedding dimensions.
- Image metadata.
- Creation timestamp.
Vector Search

MongoDB Atlas Vector Search is a planned component for semantic and visual memory retrieval.

Separate vector indexes will be maintained for incompatible embedding spaces.

This allows the system to perform similarity searches without mixing vectors generated by different embedding models


## 6. Technology Stack


| Technology | Purpose |
| --- | --- |
| C++ | Core application and memory management |
| python | Supporting visual-processing operations |
| MongoDB Atlas | Persistent memory storage |
| MongoDB C++ Driver | Database communication |
| ONNX Runtime | Text embedding inference |
| BGE-large-en-v1.5(temporary) | Text embedding generation |
| tokenizers-cpp | Text tokenization |
| OpenCV | Image processing |
| CLIP(temporary) | Proposed visual and cross-modal embeddings |
| FastAPI | Proposed Python-C++ communication layer |
| CMake | C++ project configuration and building |
| vcpkg | C++ dependency management |


## 7. Current Development Status

AGIX is being developed incrementally, with the initial focus on establishing its text embedding and persistent memory infrastructure.

Implemented and verified components

C++ development environment.

CMake-based build configuration.

ONNX Runtime integration.

BGE-large-en-v1.5 model integration.

Tokenization using tokenizers-cpp.

Text embedding generation.

1024-dimensional embedding representation.

CLS pooling and L2 normalization.

MongoDB Atlas connectivity.

MongoDB C++ driver integration.

Initial memory-storage implementation.

Current development focus

Visual processing using OpenCV.

The current research and development work is focused on determining how visual information can be processed through Python and integrated into the existing C++ memory architecture.

Planned components

Python visual-processing service.

FastAPI-based C++ integration.

CLIP visual embedding generation.

Persistent visual memory storage.

MongoDB Atlas Vector Search.

Image-to-image retrieval.

Text-to-image retrieval.

Unified multimodal memory architecture.


## 8. Development Roadmap

The following roadmap represents the intended development direction.

Phase 1 — Text Memory Foundation

- Establish the C++ core architecture.
- Integrate the BGE embedding model.
- Generate normalized text embeddings.
- Establish MongoDB connectivity.
- Implement persistent text memory storage.
Phase 2 — Visual Memory Foundation

- Integrate OpenCV.
- Develop the Python image-processing pipeline.
- Establish communication between Python and C++.
- Integrate the CLIP model.
- Generate visual embeddings
Phase 3 – Audio Module

{Yet to be designed}

Phase 4 — Multimodal Memory Storage

- Design the visual memory schema.
- Store visual embeddings in MongoDB.
- Maintain separate text and visual vector indexes.
- Associate embeddings with their original information.
Phase 5 — Semantic Retrieval

- Implement MongoDB Atlas Vector Search.
- Develop text-based semantic retrieval.
- Develop image-based similarity retrieval.
- Implement cross-modal retrieval
Phase 6 – Advanced Memory Architecture

- Make the collective memories to form assemblies
- -group of related memories
- Store, consolidate, index, encode memories to consolidated module.

## 10. Future Research directions

AGIX is intended to evolve through continuous experimentation and development.

- Advanced long-term memory architectures.
- Associative memory mechanism based on the assemblies & consolidated memory.
- Multiple modules for different type of data.
- Adopt to understand & learn from external stimulus from the world

## 11. Project Status and Scope

AGIX is currently an independent, early-stage research and development project.

Its present development focuses on building the foundational infrastructure required for a persistent AI memory system.

The project is not yet a completed Artificial General Intelligence system. The long-term AGI objective is a research vision, while the current implementation concentrates on embedding generation, memory infrastructure, database integration, and multimodal processing.


## 12. Conclusion

AGIX aims to explore the development of a persistent and extensible memory architecture for future intelligent systems.

By combining C++, neural embedding models Database and multimodal processing technologies, the project is working toward an architecture capable of storing and retrieving information across different modalities.

The long-term objective is to establish a reliable memory foundation that can eventually support AGI systems.

Project: AGIX

Development Stage: Early-stage R&D

Primary Focus: Persistent and multimodal AI memory systems

Repository: https://github.com/shijinjoylal-debug/AGIX
