# Project-1-

## Vision

This project has two components:

- **Component A: TCP Server** (listens for connections)
- **Component B: TCP Client/Worker** (connects and exchanges messages)

### Diagram

flowchart LR
  B[Component B: TCP Client/Worker] -->|TCP connect + send messages (:5000)| A[Component A: TCP Server]
  A -->|TCP responses| B
