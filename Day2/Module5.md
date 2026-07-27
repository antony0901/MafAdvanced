# Module 5
## Workflow Engine Deep Dive
Workflow and orchestration are core concepts of Agent Framework.

## Learning Objectives
- Build graph workflows
- Implement checkpoints
- Handle failures

## Topics
### Workflow Architecture
### Workflow Builder
### State Containers
### Executors
### Routing
### Checkpointing
### Long Running Workflows

## Core Patterns
### Sequential
```
Plain Text1A → B → C2 Show more lines
```

### Parallel
```
 A
/ \
B C
\ /
 D

```

### Conditional
```
Decision
 /   \
Y     N
```

### Human Approval
```
AI
 ↓
Human
 ↓
Continue
```
## Lab 5
Purchase Approval Workflow

Requirements:

- Human approval
- Escalation
- Error recovery