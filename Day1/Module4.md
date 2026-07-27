# Module 4
## Memory Architecture and Agentic RAG

This module directly extends the memory management concepts discussed in your internal authorization meeting and training material.

## Learning Objectives
- Design memory systems
- Implement Agentic RAG
- Optimize context windows

## Topics
### Memory Types
#### Session Memory
```
Current task context
```

#### Long-term Memory
```
Persistent knowledge
```

### Shared Memory
```
Multi-agent memory
```

## Context Engineering

### Compression
- Summarization
- Distillation

### Context Window Optimizations
### Token Budgeting

## RAG Strategies
### Traditional RAG
```
Query
 ↓
Vector Search
 ↓
Top K
 ↓
Prompt
```
### Agentic RAG
```
Question
      ↓
Planner Agent
      ↓
Search Agent
      ↓
Knowledge Agent
      ↓
Answer
```

## Lab 4
Build:

Enterprise Knowledge Assistant

Features:

- Azure AI Search
- Long-term memory
- Session memory
- Agentic retrieval