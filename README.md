<<<<<<< Updated upstream
# LangChain Core Concepts & Model Integrations

This repository contains a comprehensive set of Jupyter Notebooks documenting what I learned while building LLM-powered applications using LangChain. It focuses on the latest LangChain standards (such as init_chat_model), multi-provider LLM integrations (Google Gemini, OpenAI, Groq), custom tool calling, structured JSON output extraction, and advanced conversation state management.

---

## 📂 Codebase & Notebook Directory

### 1. updatedlangchain/modelintegration.ipynb — Multi-Model Provider Setup
- What I learned: How to write model-agnostic code by initializing LLM providers dynamically using init_chat_model.
- Key APIs: from langchain.chat_models import init_chat_model
- Providers: Seamless configuration for OpenAI (GPT models), Google (Gemini models), and Groq (Llama models).

### 2. updatedlangchain/1-langchainintro.ipynb — Intro to Agentic Workflows
- What I learned: How to create my first functional agent, bind simple utility tools, and run interactive invocation loops.
- Key APIs: from langchain.agents import create_agent

### 3. updatedlangchain/messages.ipynb — Messages & Conversation History
- What I learned: How chat history and context are represented in LangChain.
- Message Types:
    - SystemMessage: Sets LLM persona and behavior rules.
    - HumanMessage: Represents user inputs.
    - AIMessage: Represents assistant responses, containing token metadata and tool calls.
    - ToolMessage: Feeds execution outputs back to the model.
- Token Tracking: Inspecting token consumption via usage_metadata.

### 4. updatedlangchain/tools.ipynb — Tool Definition & Execution Loops
- What I learned: How to allow LLMs to perform external tasks (e.g., query APIs, call local functions).
- Steps implemented:
    1. Decorating Python functions with @tool.
    2. Binding tools to LLMs using model.bind_tools().
    3. Manually orchestrating the execution loop: parsing response.tool_calls, executing functions, formatting answers as ToolMessage, and invoking the model again.

### 5. updatedlangchain/structured_output.ipynb — JSON Schema Extraction
- What I learned: How to force LLMs to return reliable, validated structures (useful for building APIs).
- Validation Approaches:
    - Pydantic Models (BaseModel, Field): Full runtime validation, descriptions, and nested classes.
    - TypedDict & Annotated: Lightweight Python dict structures.
- Key APIs: model.with_structured_output(Schema, include_raw=True)

### 6. updatedlangchain/middleware.ipynb — Agent Guardrails & Custom Workflows
- What I learned: How to control inputs/outputs, add logging/analytics, handle rate-limiting, and configure error-handling fallback logic.

---

## 🛠️ Installation & Setup

### 1. Pre-requisites
- Python: Version 3.11 or higher.
- Package Manager: pip or uv.

### 2. Install Packages
Clone this repository, navigate to the folder, and run:
```bash
# Create and activate a virtual environment
python -m venv .venv
source .venv/Scripts/activate  # On Windows (Git Bash)

# Install required packages
pip install -r requirements.txt
=======
# LangChain Core Concepts & Model Integrations

This repository contains a comprehensive set of Jupyter Notebooks documenting what I learned while building LLM-powered applications using LangChain. It focuses on the latest LangChain standards (such as init_chat_model), multi-provider LLM integrations (Google Gemini, OpenAI, Groq), custom tool calling, structured JSON output extraction, and advanced conversation state management.

---

## 📂 Codebase & Notebook Directory

### 1. updatedlangchain/modelintegration.ipynb — Multi-Model Provider Setup
- What I learned: How to write model-agnostic code by initializing LLM providers dynamically using init_chat_model.
- Key APIs: from langchain.chat_models import init_chat_model
- Providers: Seamless configuration for OpenAI (GPT models), Google (Gemini models), and Groq (Llama models).

### 2. updatedlangchain/1-langchainintro.ipynb — Intro to Agentic Workflows
- What I learned: How to create my first functional agent, bind simple utility tools, and run interactive invocation loops.
- Key APIs: from langchain.agents import create_agent

### 3. updatedlangchain/messages.ipynb — Messages & Conversation History
- What I learned: How chat history and context are represented in LangChain.
- Message Types:
    - SystemMessage: Sets LLM persona and behavior rules.
    - HumanMessage: Represents user inputs.
    - AIMessage: Represents assistant responses, containing token metadata and tool calls.
    - ToolMessage: Feeds execution outputs back to the model.
- Token Tracking: Inspecting token consumption via usage_metadata.

### 4. updatedlangchain/tools.ipynb — Tool Definition & Execution Loops
- What I learned: How to allow LLMs to perform external tasks (e.g., query APIs, call local functions).
- Steps implemented:
    1. Decorating Python functions with @tool.
    2. Binding tools to LLMs using model.bind_tools().
    3. Manually orchestrating the execution loop: parsing response.tool_calls, executing functions, formatting answers as ToolMessage, and invoking the model again.

### 5. updatedlangchain/structured_output.ipynb — JSON Schema Extraction
- What I learned: How to force LLMs to return reliable, validated structures (useful for building APIs).
- Validation Approaches:
    - Pydantic Models (BaseModel, Field): Full runtime validation, descriptions, and nested classes.
    - TypedDict & Annotated: Lightweight Python dict structures.
- Key APIs: model.with_structured_output(Schema, include_raw=True)

### 6. updatedlangchain/middleware.ipynb — Agent Guardrails & Custom Workflows
- What I learned: How to control inputs/outputs, add logging/analytics, handle rate-limiting, and configure error-handling fallback logic.

---

## 🛠️ Installation & Setup

### 1. Pre-requisites
- Python: Version 3.11 or higher.
- Package Manager: pip or uv.

### 2. Install Packages
Clone this repository, navigate to the folder, and run:
```bash
# Create and activate a virtual environment
python -m venv .venv
source .venv/Scripts/activate  # On Windows (Git Bash)

# Install required packages
pip install -r requirements.txt
```

### 3. Set Up Environment Variables (.env)
Create a file named .env in the root folder to securely load your API keys:
```env
# Google Gemini API Key
GOOGLE_API_KEY=your_google_gemini_api_key_here

# OpenAI API Key
OPENAI_API_KEY=your_openai_api_key_here

# Groq API Key
GROQ_API_KEY=your_groq_api_key_here
```

---

## 📓 Running the Notebooks
You can run these notebooks inside VS Code with the Jupyter extension or by starting a Jupyter Lab server:
```bash
jupyter lab
```
When running each notebook:
1. Make sure the kernel is set to your active virtual environment (.venv).
2. The dotenv package will automatically load your API keys from .env on runtime.
>>>>>>> Stashed changes
