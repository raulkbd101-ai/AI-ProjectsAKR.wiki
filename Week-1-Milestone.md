## Data flow

```text
Job description or search query
             │
             ▼
Read eligible evidence claims from SQLite
             │
             ├── Lexical keyword overlap
             │
             └── Local Ollama embeddings
                    │
                    ▼
             Semantic similarity
                    │
                    ▼
       Combine scores (65% / 35%)
                    │
                    ▼
Return ranked evidence with persona and provenance
             │
             ▼
Human reviews evidence before reusing it