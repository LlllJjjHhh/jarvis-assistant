```mermaid
graph TD
    User --> Jarvis_API
    Jarvis_API --> LLM
    LLM --> Memory
    Memory --> Tools
```