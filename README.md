# Project-1-

## Vision

This project has two components:

1. **Component A: API Service**
2. **Component B: Client/Worker Service**

### Architecture Diagram

flowchart LR
  B[Component B: Client/Worker] -->|HTTP REST (JSON)| A[Component A: API Service]
  A -->|HTTP Response| B
