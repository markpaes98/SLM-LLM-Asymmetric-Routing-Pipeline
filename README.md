# SLM-LLM Asymmetric Model Routing Architectures

This project explores two setups for managing interactions between Small Language Models (SLMs) and Large Language Models (LLMs). The goal is to balance compute costs, speed, and reasoning capabilities. 

LLMs are powerful but expensive and slow. SLMs are cheap and fast but struggle with complex reasoning. This notebook tests two patterns to combine them efficiently.

## 1. Confidence-Based Cascade (Dynamic Routing)
This approach relies on the SLM judging its own capability.
*   **The SLM Node:** A local model (`Qwen2.5-0.5B-Instruct`) generates an answer and appends a structured confidence score (1 to 10) based on a constrained prompt.
*   **The LLM Node:** A larger model (`gemini-1.5-pro`) acts as a fallback for complex queries.
*   **The Router:** A regex parser extracts the SLM's confidence score and triggers the LLM if the score misses the set threshold.

## 2. Semantic Pre-Routing
This setup routes the prompt before any text generation happens.
*   **The Embedding Model:** A lightweight model (`all-MiniLM-L6-v2`) creates vector embeddings of the incoming prompt.
*   **Anchor Intents:** The system compares the prompt's embedding to predefined "simple" and "complex" anchor questions using cosine similarity.
*   **Execution:** If the query's meaning aligns with complex reasoning, the system bypasses the SLM entirely and sends the prompt straight to the LLM to save compute time.
