# Proposed Architecture: Modular LLM Engine

I propose a modular, service-oriented architecture. This isolates concerns, allows for independent development and scaling of components, and makes it easy to swap out models or data sources in the future.

Here is a visual representation of the components:

```
+-----------------+      +----------------------+      +---------------------+
|                 |      |                      |      |                     |
|   API Gateway   |<---->|  Task Orchestrator   |<---->|   Core LLM Service  |
|  (e.g., FastAPI)|      |       (Agents)       |      | (Wrapper for Ollama)|
|                 |      |                      |      |                     |
+-----------------+      +-----------+----------+      +----------+----------+
       ^                             |                           ^
       |                             |                           |
+------+---------+                   |                           |
|                |                   |                           |
|  Future Clients|                   v                           v
| (Web UI, etc.) |      +----------------------+      +---------------------+
|                |      |                      |      |                     |
+----------------+      |  Vector Database     |      |   Ollama Server     |
                        | (e.g., ChromaDB)     |      | (Running DeepSeek)  |
                        |                      |      |                     |
                        +----------------------+      +---------------------+
```

---

### Component Breakdown:

1.  **Ollama Server:**
    *   **Purpose:** This is the runtime for the actual LLM (e.g., DeepSeek). It's responsible for loading the model into memory and exposing it on a local port. We will treat this as a managed, third-party component.

2.  **Core LLM Service (Python + FastAPI):**
    *   **Purpose:** This is a crucial abstraction layer. It acts as a dedicated wrapper around the Ollama Server. No other service should talk to Ollama directly.
    *   **Responsibilities:**
        *   Exposes a clean, internal-only API (e.g., `/generate`).
        *   Handles the direct communication with Ollama's API.
        *   Manages model-specific configurations (e.g., temperature, top_p).
    *   **Justification:** If we ever decide to switch from Ollama to another LLM serving technology, we only need to update this single service.

3.  **Vector Database (e.g., ChromaDB):**
    *   **Purpose:** To give the LLM long-term memory and context about the documents from the "Investigación de Crédito" department. This is the foundation for Retrieval-Augmented Generation (RAG).
    *   **Process (RAG):**
        1.  Documents are uploaded.
        2.  They are chunked into smaller pieces.
        3.  Each piece is converted into a vector embedding (a numerical representation).
        4.  These vectors are stored in ChromaDB.
    *   **Justification:** This is how we enable the LLM to answer questions about specific documents without needing to pass the entire document in every prompt.

4.  **Task Orchestrator (Python "Agents"):**
    *   **Purpose:** This is the "brain" of the operation. Instead of just passing raw prompts to the LLM, we'll have specialized "agents" for specific business tasks.
    *   **Responsibilities:**
        *   Receives a request (e.g., "compare these two reports").
        *   Queries the Vector DB to find relevant context.
        *   Constructs a detailed, effective prompt (this is "prompt engineering").
        *   Sends the prompt to the Core LLM Service.
        *   Receives the raw LLM output and parses it into a structured, usable format (e.g., JSON).
    *   **Example Agents:** `DocumentComparisonAgent`, `RiskAnalysisAgent`, `DataExtractionAgent`.

5.  **API Gateway (Python + FastAPI):**
    *   **Purpose:** This is the single, public-facing entry point for the entire engine. Any future client (a web UI, another microservice, etc.) will interact only with this gateway.
    *   **Responsibilities:**
        *   Exposes business-friendly endpoints (e.g., `POST /api/v1/compare`, `POST /api/v1/analyze`).
        *   Handles request validation and authentication.
        *   Routes requests to the appropriate agent in the Task Orchestrator.

### Phased Implementation Plan:

1.  **Phase 1: Foundational Setup.**
    *   Script the setup for Ollama and pulling the DeepSeek model.
    *   Build the **Core LLM Service** in Python. Create one endpoint that can successfully pass a prompt to Ollama and return the response.
2.  **Phase 2: RAG Implementation.**
    *   Set up ChromaDB.
    *   Create the document ingestion pipeline (chunking, embedding, storing).
    *   Build a basic **Task Orchestrator** with a single agent that can answer a question about an uploaded document using RAG.
3.  **Phase 3: Full Gateway and Agent Architecture.**
    *   Implement the **API Gateway**.
    *   Refactor the Orchestrator to support multiple, distinct agents.
