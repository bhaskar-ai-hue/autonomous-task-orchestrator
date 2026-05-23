# 🤖 Autonomous Task Orchestrator
## Recursive Task-Planning, Prioritization & Self-Building Agentic Loop

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Agentic AI](https://img.shields.io/badge/Agentic_AI-Orchestration-orange?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/bhaskar-ai-hue/autonomous-task-orchestrator)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**Autonomous Task Orchestrator** is an enterprise-grade experimental framework designed for building self-directing, recursive agent loops. By combining structured function repositories (`functionz`), real-time LLM reasoning, and dynamic task-prioritization engines, the system is capable of decomposing complex, high-level business objectives into sequential tasks, executing them autonomously, and writing new functions to expand its own capabilities.

---

## 📐 Architecture & Core Mechanics

The framework coordinates a continuous execution loop consisting of four primary phases:

```mermaid
graph TD
    A["🎯 Define Objective"] --> B["📋 Task Queue (Dynamic Planning)"]
    B --> C["⚡ Prioritization Engine (LLM Sorting)"]
    C --> D["🏃 Task Execution Loop"]
    D --> E["💾 Memory Persistence (Context Feedback)"]
    E -->|Analyze Results & Create Next Tasks| B
```

1. **Dynamic Task Planning**: Splits any compound, high-level user objective dynamically into independent, sequential tasks.
2. **Prioritization Engine**: Runs real-time, LLM-based priority sorting on the task list, adapting to new findings in the execution trace.
3. **Execution Loop**: Executes the highest-priority task using registered workspace functions or dynamically writing new code to complete them.
4. **Memory Feedback Loop**: Persists outputs and telemetry to vector databases and local indexes, feeding context back into the planning phase.

---

## 🛠️ Core Technological Features

*   **Self-Building Code Engine**: Allows the agent to automatically write, review, and register new Python functions in real-time when existing tools do not suffice.
*   **The Functionz Framework**: A graph-based structure for storing, managing, and executing functions from a secure database, tracking imports, dependencies, and credentials.
*   **Interactive Visual Dashboard**: A built-in web interface showing real-time execution steps, telemetry logs, dynamic dependency maps, and API credential management.
*   **Zero-Overhead Memory**: Designed to load and execute plugins securely with robust, sandboxed execution tracing.

---

## 🚀 Quick Start

To explore the orchestrator and run the visual management dashboard:

### 1. Install Dependencies
```bash
pip install flask db-sqlite3 openai
```

### 2. Launch the Application Server
Create a `main.py` entry point:
```python
import babyagi
import os

app = babyagi.create_app('/dashboard')

# Securely inject your OpenAI API key
if 'OPENAI_API_KEY' in os.environ:
    babyagi.add_key_wrapper('openai_api_key', os.environ['OPENAI_API_KEY'])

@app.route('/')
def home():
    return 'Welcome to the Orchestrator. Visit <a href="/dashboard">/dashboard</a> to monitor logs.'

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=8080)
```

Run the script:
```bash
python main.py
```

### 3. Open the Dashboard
Navigate to **`http://localhost:8080/dashboard`** to visualize active agents, review generated code outputs, and input secret keys.

---

## 📐 Basic Usage & Custom Functions

You can register custom python tools that the orchestrator can call during its execution loop:

```python
import babyagi

# 1. Register a standard function
@babyagi.register_function()
def fetch_corporate_status():
    return "Operations are running normally."

# 2. Register a function that depends on another tool
@babyagi.register_function(dependencies=["fetch_corporate_status"])
def generate_report():
    status = fetch_corporate_status()
    return f"Weekly Report: {status}"

# Execute the function through the manager
print(babyagi.generate_report())
```

---

## 🧬 Experimental Self-Building Agents

The framework includes experimental self-building pipelines showing how coding agents leverage existing tools to write new ones:

### 1. Dynamic Task Decomposition (`process_user_input`)
Determines whether to run an existing tool or write a new one from scratch to resolve a query. If new code is needed, it segments the logic, codes the helper functions, and compiles them.
```python
import babyagi

babyagi.add_key_wrapper('openai_api_key', os.getenv('OPENAI_API_KEY'))
babyagi.load_functions("drafts/code_writing_functions")

babyagi.process_user_input("Fetch the latest news from ESPN and send a summary email to architect@abccompany.com")
```

### 2. Multi-Task Self-Evolution Loop (`self_build`)
Generates multiple distinct tasks a specific user persona might ask, executing them sequentially to expand the function database:
```python
import babyagi

babyagi.add_key_wrapper('openai_api_key', os.getenv('OPENAI_API_KEY'))
babyagi.load_functions("drafts/code_writing_functions")
babyagi.load_functions("drafts/self_build")

# Generates 3 developer tools autonomously
babyagi.self_build("A software engineer at an enterprise company.", 3)
```

---

## 🏛️ Open-Source Origin & Compliance

This repository is built upon the classic, world-famous **BabyAGI** architecture originally designed by **Yohei Nakajima** (released in March 2023 under the MIT License). 

*   **Original Foundation**: [https://github.com/yoheinakajima/babyagi](https://github.com/yoheinakajima/babyagi)
*   **License Compliance**: Released fully under the permissive **MIT License**, permitting unrestricted modifications, distributions, and commercial adaptations.
*   **Original License Notice**: The underlying framework logic remains open-source, preserving all original licensing credits as outlined in the [LICENSE](LICENSE) file.
