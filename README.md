# Graph-Augmented Architectural Anti-Pattern Detector & Refactoring Engine

> **Status:** In Progress (Architecture & Core Design Phase)

A static-analysis and AI-assisted refactoring pipeline that combines Python AST/call-graph metrics with local open-weights LLMs (`Qwen2.5-Coder` via Ollama) to detect structural anti-patterns (e.g., God Classes, monolithic `if/else` dispatchers) and refactor them into Gang of Four (GoF) design patterns—verified by automated `pytest` regression checks.

## Planned Architecture
