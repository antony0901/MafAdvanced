# Module 2
## Advanced Agent Design Patterns

## Learning Objectives
- Design specialized agents
- Use Agent-as-Tool
- Build reusable agent skills

## Topics
### Agent Roles
- Research Agent
    - Responsibilities:
        - Information retrieval
        - Knowledge synthesis

- Coding Agent
    - Responsibilities:
        - Code generation
        - Refactoring

- Review Agent
    - Responsibilities:
        - Security reviews
        - Quality reviews

- Coordinator Agent
    - Responsibilities:
        - Task decomposition
        - Agent routing

### Agent Design patterns

### Specialist agent
```
One domain
One responsibility
```

### General Purpose Agent
```
Multi-domain
Large capability set
```

### Manager/Sub-agent
```
Manager
 ├─ Research
 ├─ Coding
 └─ QA
```
### Agent as a Tool
Tool-enabled delegation capability supported by Agent Framework

## Lab 2
Build:
- Reasearch Agent
- Coding Agent
- Security Agent

Convert each into reusable tools