# ACME: Adaptive Cognitive Memory Engine

### An Adaptive Cognitive Memory Engine for Personalized AI Learning Assistants Using EEG-Derived Cognitive States

## 1. Project Overview

ACME is an AI-powered adaptive memory system designed for personalized learning assistants.

It integrates EEG-derived cognitive-state estimation, conversational memory management, semantic retrieval, and a Large Language Model (LLM) to generate personalized and context-aware responses.

Unlike traditional AI assistants that primarily depend on the current conversation, ACME maintains persistent memories and uses the learner's cognitive context to influence memory management and retrieval.

## 2. Problem Statement

Traditional AI learning assistants face several limitations:

- Limited ability to retain important information across conversations.
- Difficulty retrieving relevant information from previous interactions.
- Generic responses that may not consider the learner's cognitive context.
- Memory management that does not account for the learner's state when information is recorded.

ACME aims to address these challenges by integrating EEG-derived cognitive information with persistent AI memory.

## 3. Proposed Solution

ACME combines five major components:

- **EEG Cognitive-State Estimation:** Estimates attention, workload, drowsiness/fatigue, and engagement-related states.
- **Conversational Memory:** Stores and manages important information from user interactions.
- **Semantic Embeddings:** Uses MiniLM to convert text into numerical vector representations.
- **FAISS Retrieval:** Retrieves semantically relevant memories efficiently.
- **Gemma 2B:** Generates personalized explanations using retrieved context.

## 4. System Architecture

The ACME workflow consists of the following stages:

1. User interacts with the AI learning assistant.
2. Conversational information is processed and stored as memories.
3. EEG signals are processed using Welch Power Spectral Density (PSD).
4. Extracted frequency-band features are passed to Random Forest classifiers.
5. Estimated cognitive states are combined into a cognitive-context score.
6. MiniLM generates embeddings for stored memories and user queries.
7. FAISS retrieves semantically relevant memories.
8. Cognitive-aware retrieval (C-RAG) combines semantic similarity with memory scoring.
9. Selected memories and cognitive context are provided to Gemma 2B.
10. Gemma generates a personalized response.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| NumPy & Pandas | Data processing |
| SciPy | EEG signal processing and Welch PSD |
| Scikit-learn | Random Forest classification |
| MiniLM (all-MiniLM-L6-v2) | Text embeddings |
| FAISS | Vector similarity search |
| Gemma 2B (PyTorch) | Response generation |
| RAG / C-RAG | Context-aware information retrieval |
| Kaggle | Development environment |

## 6. EEG Cognitive-State Estimation

The project uses EEG-derived spectral features to estimate four cognitive signals:

- Attention
- Workload
- Drowsiness/Fatigue proxy
- Engagement proxy

Welch PSD is used to extract frequency-domain features, followed by Random Forest classification.

### Classification Results

| Cognitive State | Accuracy |
|---|---:|
| Attention | 72.56% |
| Workload | 83.00% |
| Drowsiness/Fatigue proxy | 75.59% |
| Engagement proxy | 85.71% |

## 7. Adaptive Memory Management

ACME introduces a memory-scoring mechanism that considers:

- Importance of information
- Recency of information
- Cognitive context during memory creation
- Revision value

Based on the memory score, memories can be assigned lifecycle states:

- STRENGTHEN
- RETAIN
- REMOVE

This allows the system to manage stored information dynamically.

## 8. Cognitive-Aware Retrieval (C-RAG)

C-RAG enhances conventional semantic retrieval by combining:

- Semantic similarity from MiniLM and FAISS.
- Persistent memory scores.
- Cognitive context of the learner.

In the controlled retrieval benchmark:

| Retrieval Method | Mean Reciprocal Rank (MRR) |
|---|---:|
| Semantic retrieval | 0.95 |
| Semantic + Recency | 0.95 |
| ACME Cognitive-Aware Retrieval | 1.00 |

Recall@5 was 1.00 for all three configurations.

## 9. Key Features

- Personalized AI learning assistance.
- Persistent conversational memory.
- EEG-informed cognitive context.
- Semantic memory retrieval.
- Importance- and recency-based memory management.
- Cognitive-aware retrieval and response generation.
- Local Gemma 2B model integration.

 ##10. Future Enhancements

- Real-time EEG integration.
- Improved cognitive-state estimation.
- More advanced personalized learning strategies.
- Real-world deployment and user studies.
- Further optimization of memory retrieval and response generation.

## 11. Project Information

**Project:** ACME – Adaptive Cognitive Memory Engine

**Domain:** Artificial Intelligence, Generative AI, Machine Learning, EEG Signal Processing, Retrieval-Augmented Generation.

**Development Environment:** Kaggle Notebook

**Institution:** VIT-AP University

---

*Note: The reported results are experimental results from the project evaluation. They do not establish improved human learning outcomes, which require further user studies.*
