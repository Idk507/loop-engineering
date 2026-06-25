
```
                    User
                      │
                      ▼
              API Gateway (FastAPI)
                      │
                      ▼
             Request Orchestrator
                      │
         ┌────────────┼─────────────┐
         │            │             │
         ▼            ▼             ▼
 Context Engine   Memory Layer   Planner
         │            │             │
         └────────────┼─────────────┘
                      ▼
               LangGraph Runtime
                      │
      ┌───────────────┼────────────────┐
      ▼               ▼                ▼
 Tool Executor   Reflection      Evaluator
      │               │                │
      └───────────────┼────────────────┘
                      ▼
             Retry Controller
                      │
             Human Approval
                      │
                      ▼
               Final Response
```

This is essentially how enterprise AI systems are structured today.

---

# Technologies

* LangGraph
* langchain-core
* AzureChatOpenAI
* Pydantic v2
* Azure Identity
* Azure AI Search
* Azure Blob Storage
* Azure Cosmos DB
* LangSmith
* OpenTelemetry
* FastAPI
* Redis
* PostgreSQL
* Docker
* Playwright
* MCP
* Browser Use
* Azure Key Vault


---


## Section 1

Enterprise Agent Architecture


* Controllers
* Coordinators
* Executors
* Supervisors
* Planners
* Workers

---

## Section 2

Context Engineering

This is probably the most important topic in modern Agentic AI.

Dynamic Context Construction

Prompt Compression

Context Ranking

Context Budgeting

Lost in the Middle

Scratchpads

Working Memory

Instruction Hierarchy

System Prompt Engineering

Task Context

Retrieved Context

Execution Context

Reflection Context

Memory Context

Adaptive Prompt Assembly

Semantic Compression

Window Management

Context Refresh Policies

---

## Section 3

Memory

Instead of "ConversationBufferMemory", we'll build enterprise memory.

Including

Working Memory

Semantic Memory

Episodic Memory

Long-Term Memory

Procedural Memory

Execution Memory

Failure Memory

Reflection Memory

Knowledge Memory

Memory Consolidation

Memory Retrieval

Memory Ranking

Memory Expiration

Memory Compression

---

## Section 4

Planning

Different planning algorithms

ReAct

Plan-and-Execute

Tree of Thoughts

Graph of Thoughts

Self Discover

LLM Compiler

Hierarchical Planning

Task Decomposition

Dynamic Planning

Adaptive Planning

---

## Section 5

Loops

Planner Loop

Execution Loop

Retry Loop

Reflection Loop

Critique Loop

Repair Loop

Verification Loop

Safety Loop

Human Loop

Termination Logic

Budget Controllers

---

## Section 6

Tool Calling

Azure AI Search

SQL

Python

Playwright

Browser Use

REST APIs

MCP

GitHub

Filesystem

Docker

Code Execution

---

## Section 7

Evaluation

Hallucination Detection

Grounding Verification

Fact Checking

Confidence Estimation

Policy Validation

Output Quality

Risk Scoring

Safety Checks

---

## Section 8

Observability

LangSmith

Tracing

OpenTelemetry

Logging

Metrics

Prompt Versioning

Token Accounting

Latency Monitoring

---

## Section 9

Deployment

Docker

Azure Container Apps

AKS

Azure Functions

GitHub Actions

Terraform

Managed Identity

Key Vault

Scaling

CI/CD

---

# Final Project

The finished project will look something like

```
enterprise-agent/
│
├── api/
├── config/
├── agents/
│   ├── planner/
│   ├── executor/
│   ├── evaluator/
│   ├── critic/
│   ├── supervisor/
│   └── approval/
│
├── context/
│   ├── builder/
│   ├── ranking/
│   ├── compression/
│   ├── budgeting/
│   └── retrieval/
│
├── memory/
│   ├── working/
│   ├── episodic/
│   ├── semantic/
│   ├── procedural/
│   ├── long_term/
│   └── consolidation/
│
├── graph/
│
├── nodes/
│
├── tools/
│
├── evaluators/
│
├── retry/
│
├── prompts/
│
├── rag/
│
├── telemetry/
│
├── security/
│
├── tests/
│
├── docker/
│
└── deployment/
```

---
