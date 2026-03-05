## Overview

This project is an experimental AI personal assistant designed to automate everyday tasks using modern AI techniques. It leverages agent-based workflows, tool integration, and task planning to perform intelligent task execution and information retrieval.

The assistant integrates with external APIs such as LangChain and Wikipedia to enable Retrieval-Augmented Generation (RAG), allowing it to provide more accurate and context-aware responses.

## Technologies Used

- **Google Cloud Platform (GCP)**
- **Vertex AI**
- **Gemini 2.5 Flash**
- **LangChain**
- **Wikipedia API (for RAG capabilities)**
- **Google Search integration for real-time information retrieval**

## Key Features

- Agent-based task automation
- Tool usage and orchestration
- Task planning and execution
- Retrieval-Augmented Generation (RAG)
- Real-time information retrieval via Google Search

## Architecture diagram
ai-agents-adk/
└── personal_assistant/
    ├── .env
    ├── __init__.py
    ├── agent.py
    ├── custom_functions.py
    ├── custom_agents.py
    └── third_party_tools.py
