# RAG System Query Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Frontend as Frontend<br/>(script.js)
    participant API as FastAPI<br/>(app.py)
    participant RAG as RAG System<br/>(rag_system.py)
    participant Session as Session Manager<br/>(session_manager.py)
    participant AI as AI Generator<br/>(ai_generator.py)
    participant Tools as Tool Manager<br/>(search_tools.py)
    participant Vector as Vector Store<br/>(vector_store.py)
    participant Claude as Claude API

    User->>Frontend: Types "What is MCP?" & clicks send
    Frontend->>Frontend: Show loading animation
    Frontend->>+API: POST /api/query<br/>{query: "What is MCP?", session_id: null}
    
    API->>+RAG: query("What is MCP?", session_id)
    
    RAG->>+Session: create_session() if needed
    Session-->>-RAG: new session_id
    
    RAG->>+Session: get_conversation_history(session_id)
    Session-->>-RAG: previous messages (if any)
    
    RAG->>+AI: generate_response(prompt, history, tools, tool_manager)
    
    AI->>+Claude: Initial API call with tools<br/>System: "You are an AI assistant..."<br/>User: "Answer this question: What is MCP?"
    Claude-->>-AI: Response with tool_use<br/>search_course_content(query="MCP")
    
    AI->>+Tools: execute_tool("search_course_content", query="MCP")
    Tools->>+Vector: search(query="MCP", course_name=None, lesson_number=None)
    
    Vector->>Vector: Embed query using SentenceTransformer
    Vector->>Vector: Search ChromaDB collections
    Vector->>Vector: Apply filters (none in this case)
    Vector-->>-Tools: SearchResults(documents, metadata, distances)
    
    Tools->>Tools: Format results with course/lesson context
    Tools->>Tools: Store sources in last_sources
    Tools-->>-AI: Formatted search results
    
    AI->>+Claude: Follow-up API call with tool results<br/>Tool result: "[Course Title - Lesson X] content..."
    Claude-->>-AI: Final synthesized answer
    
    AI-->>-RAG: Generated response text
    
    RAG->>+Tools: get_last_sources()
    Tools-->>-RAG: ["Course Title - Lesson X", ...]
    
    RAG->>+Session: add_exchange(session_id, query, response)
    Session-->>-RAG: Updated history
    
    RAG->>+Tools: reset_sources()
    Tools-->>-RAG: Sources cleared
    
    RAG-->>-API: (response, sources)
    
    API-->>-Frontend: QueryResponse<br/>{answer: "...", sources: [...], session_id: "..."}
    
    Frontend->>Frontend: Remove loading animation
    Frontend->>Frontend: Render markdown response
    Frontend->>Frontend: Show collapsible sources
    Frontend->>User: Display answer with sources
```

## System Architecture Overview

```mermaid
flowchart TD
    A[User Input] --> B[Frontend JavaScript]
    B --> C[FastAPI Server]
    C --> D[RAG System]
    
    D --> E[Session Manager]
    D --> F[AI Generator]
    
    F --> G[Claude API]
    F --> H[Tool Manager]
    
    H --> I[Course Search Tool]
    I --> J[Vector Store]
    J --> K[ChromaDB]
    J --> L[SentenceTransformer]
    
    M[Document Processor] --> K
    N[Course Documents] --> M
    
    subgraph "Data Flow"
        O[Query] --> P[Embed]
        P --> Q[Search]
        Q --> R[Format]
        R --> S[Generate]
        S --> T[Response]
    end
    
    subgraph "Storage"
        K --> U[Course Metadata]
        K --> V[Course Chunks]
        E --> W[Session History]
    end
```

## Key Components Interaction

```mermaid
graph LR
    subgraph "Frontend Layer"
        A[HTML/CSS/JS]
    end
    
    subgraph "API Layer"
        B[FastAPI Routes]
        C[CORS/Middleware]
    end
    
    subgraph "Business Logic"
        D[RAG System]
        E[Document Processor]
        F[Session Manager]
    end
    
    subgraph "AI Layer"
        G[AI Generator]
        H[Tool Manager]
        I[Search Tools]
    end
    
    subgraph "Data Layer"
        J[Vector Store]
        K[ChromaDB]
        L[Course Documents]
    end
    
    A <--> B
    B --> D
    D <--> E
    D <--> F
    D <--> G
    G <--> H
    H <--> I
    I <--> J
    J <--> K
    E --> L
```