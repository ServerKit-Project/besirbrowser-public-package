# What is BeSir Browser?

BeSir Browser is an AI-powered conversational interface application that provides intelligent chat capabilities with advanced features including Model Context Protocol (MCP) integration, RAG (Retrieval-Augmented Generation), and multi-model AI support.

## Core Purpose

BeSir Browser serves as a unified platform for interacting with various AI models through an intuitive chat interface, enabling users to:

- **Conduct AI conversations** with support for multiple AI providers (Anthropic Claude, OpenAI, etc.)
- **Extend AI capabilities** through MCP (Model Context Protocol) tool integration
- **Access knowledge bases** via RAG-powered document search and retrieval
- **Manage multiple conversations** through sessions, rooms, and chat controllers
- **Deploy flexibly** as either a desktop application (Electron) or web application

## Key Features

### AI Chat Interface
- Real-time streaming chat responses with SSE (Server-Sent Events)
- Multi-turn conversations with context management
- Support for file attachments (images, documents, PDFs, Excel files, etc.)
- Customizable system prompts per conversation
- Automatic conversation title generation

### Model Context Protocol (MCP)
- Connect to external MCP servers to extend AI capabilities with custom tools
- Dynamic tool discovery and execution
- Both internal and external MCP service support
- Real-time MCP server connection management

### RAG (Retrieval-Augmented Generation)
- Vector database integration (Milvus, Pinecone)
- Document ingestion and chunking with semantic analysis
- Embedding generation using OpenAI or local providers
- Similarity search for contextually relevant information retrieval
- Enable/disable RAG search per conversation

### Multi-Model Support
- Unified interface for different AI models (Claude, GPT, etc.)
- Model-specific handling through ModelWrapper abstraction
- LangGraph-based workflow orchestration
- Flexible model configuration per tenant/session

### Session & Room Management
- **Sessions**: Represent connections to different AI tenants/configurations
- **Rooms**: Conversation containers within a session with specific settings
- **Chat Controllers**: Individual chat threads within rooms with independent histories
- Persistent storage with SQLite (dev) or PostgreSQL (prod)

### Web Search Integration
- Optional web search capabilities for up-to-date information
- Seamless integration with AI responses

## Architecture Highlights

### Deployment Modes
1. **Desktop Mode (Electron)**: Full-featured desktop application with local file access
2. **Web Mode**: Browser-based deployment with API server backend
3. **Hybrid Mode**: Electron app with separate server for distributed deployments

### Technology Stack
- **Frontend**: React + TypeScript + Vite with Radix UI components
- **Backend**: Node.js + Express + TypeScript
- **AI Integration**: Anthropic SDK, OpenAI SDK, LangChain/LangGraph
- **Database**: Prisma ORM (SQLite for dev, PostgreSQL for production)
- **Vector Search**: Milvus or Pinecone for RAG functionality
- **Desktop**: Electron for cross-platform desktop app

### Monorepo Structure
- **packages/main**: Electron main process (Node.js runtime)
- **packages/renderer**: React-based UI (runs in Electron or browser)
- **packages/server**: Express API server with AI/MCP/RAG logic
- **packages/shared**: Shared TypeScript types and utilities

## Use Cases

- **AI-Powered Development**: Use MCP tools to interact with codebases, APIs, and development tools
- **Knowledge Base Queries**: Leverage RAG to search through large document collections
- **Multi-Model Experimentation**: Switch between different AI models within the same interface
- **Team Collaboration**: Deploy as web app for shared AI access across teams
- **Personal AI Assistant**: Run locally as desktop app with full privacy control
- **Enterprise Integration**: Connect to custom AI deployments and internal knowledge bases

## Target Users

- Developers looking for AI coding assistance with tool integration
- Teams needing shared access to AI models with custom knowledge bases
- Organizations requiring flexible AI deployment options (cloud or on-premise)
- Power users wanting advanced AI features like RAG and MCP in a single interface
- Enterprises seeking to integrate multiple AI providers with internal tools and data

---

**Built by Serverkit Inc. for ZeroBase**
