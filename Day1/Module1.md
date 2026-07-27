# Module 1

## Microsoft Agent Framework Architecture Deep Dive

## Learning Objectives
After this module students will be able to:

- Explain MAF runtime architecture
- Understand agent lifecycle
- Design scalable agent systems
- Select proper agent implementations

## Theory

Evolution of AI systems
```
Chatbot
    ↓
Copilot
    ↓
Agent
    ↓
Multi-Agent System
```

Components of MAF

- Agents
- Workflows
- Orchestration
- Tools
- Context Providers
- Session Management
- Middleware
- Telemetry

These are the primary framework capabilities described in Microsoft Agent Framework documentation.

## Deep Dive topics

### Agent Runtime
- Agent lifecycle
- Execution loop
- Message processing
- Tool execution pipeline

### Chat Client Layer
- Azure OpenAI
- Azure AI Foundry
- OpenAI
- Multi-provider support

### Session Management
- Session lifecycle
- State persistence
- Context handling

### Internal Request Flow
```
Request
    ↓
Agent
    ↓
Memory
    ↓
Reasoning
    ↓
Tool Selection
    ↓
Execution
    ↓
Response
```

## Hands-on lab 1
Build a custom:
- ChatClientAgent
- Memory provider
- Middleware pipeline