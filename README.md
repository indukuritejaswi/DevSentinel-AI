# DevSentinel AI
### Autonomous Multi-Agent Software Engineering & Bug Resolution Platform

**Domain:** Agentic AI and Multi-Agent Systems

**Tagline:** Detect. Investigate. Debug. Validate.

## About the Project

DevSentinel AI is an AI-powered project that aims to make software debugging easier by using multiple AI agents to work together.

The idea is to build a platform where developers can connect their GitHub repositories, analyze their code, identify bugs and understand why errors occur. Based on the findings, the AI agents will suggest possible fixes and check those fixes through automated testing.

The platform will also use Retrieval-Augmented Generation (RAG) to find relevant information from source code, documentation and previously encountered bugs, helping the agents provide better solutions.

## Key Objectives

- Analyze source code and identify potential issues.
- Investigate errors and understand their possible causes.
- Use RAG to retrieve relevant code and technical information.
- Generate suggestions for fixing identified bugs.
- Run automated tests to check proposed fixes.
- Display analysis reports and testing results.
- Allow developers to review changes before applying them.

## AI Agents

The platform is planned around three specialized AI agents:

### 1. Code Analysis Agent
Responsible for examining source code and identifying possible bugs and code-quality issues.

- Retrieves code from GitHub repositories.
- Checks for potential programming errors.
- Generates code analysis reports.

### 2. Debugging Agent
Responsible for investigating bugs and suggesting possible solutions.

- Analyzes errors and stack traces.
- Identifies possible root causes.
- Uses RAG to retrieve relevant information.
- Generates suggested code fixes.

### 3. Testing & Review Agent
Responsible for checking whether the suggested fixes work as expected.

- Generates test cases.
- Runs tests using Docker containers.
- Checks test results and identifies failures.
- Prepares testing reports for developers.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| Agent Frameworks | LangGraph, CrewAI |
| LLM Integration | LangChain |
| LLM Providers | Gemini, Groq, Ollama |
| Database | Supabase |
| Vector Database | ChromaDB |
| Embeddings | Sentence Transformers |
| Tool Communication | MCP |
| Containerization | Docker |
| Monitoring | LangSmith, Prometheus, Grafana |
| Cloud Platform | Cloudflare |

## RAG Implementation

RAG will help the Debugging Agent find useful information before suggesting a solution.

**Planned workflow:**

1. Collect source code, documents and error information.
2. Split the content into smaller chunks.
3. Generate embeddings using Sentence Transformers.
4. Store the embeddings in ChromaDB.
5. Retrieve information related to the reported bug.
6. Pass the retrieved information to the Debugging Agent.
7. Generate a solution based on the available context.

## External Integrations

The project plans to integrate with the following tools and services:

- GitHub API – Repository and source code access.
- Sentry – Error and exception tracking.
- SonarQube – Code-quality analysis.
- Docker Engine API – Test execution.
- GitHub Actions API – Automated workflows.
- Jira API – Bug and task tracking.
- Stack Exchange API – Technical information.
- PyPI API – Python package information.
- Slack API – Developer notifications.

## Application Modules

The application is planned to include:

- Login and Registration
- Developer Dashboard
- Repository Management
- Code Analysis
- Debugging Workspace
- Testing and Review

## Expected Outcome

The goal is to build a platform where multiple AI agents work together to help developers analyze code, investigate bugs, suggest fixes and test solutions in one place.

Developers will be able to review the suggested changes and decide whether to apply them to their repositories.

## Project Status

**Planning and Design Phase**

The project idea, architecture, technology stack and responsibilities of the three AI agents have been defined. Implementation is planned as the next step.
