# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
# Quick start (recommended)
./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Package Management
```bash
# Install dependencies
uv sync

# Add new dependency
uv add <package_name>
```

### Environment Setup
- Create `.env` file in root with `ANTHROPIC_API_KEY=your_key_here`
- Python 3.13+ required
- Uses uv for package management

## Architecture Overview

### High-Level Design
This is a Retrieval-Augmented Generation (RAG) system that combines semantic search with AI-powered question answering. The system follows a modular architecture with clear separation of concerns:

**Data Flow**: User Query → FastAPI → RAG System → AI Generator → Tool Manager → Vector Store → ChromaDB

### Core Components and Interactions

1. **RAG System (`rag_system.py`)** - Central orchestrator that coordinates all components
   - Manages session state and conversation history
   - Orchestrates the query→search→generate→response pipeline
   - Integrates document processing, vector search, and AI generation

2. **Tool-Based Search Architecture** - AI decides when and how to search
   - `search_tools.py`: Defines search tools available to Claude
   - `ai_generator.py`: Handles Claude API calls with tool execution
   - Claude makes autonomous decisions about when to search course content
   - Tools execute vector searches and format results for AI consumption

3. **Document Processing Pipeline** (`document_processor.py`)
   - Extracts structured course metadata (title, instructor, lessons)
   - Implements sentence-aware chunking with configurable overlap
   - Creates contextual chunks with course/lesson prefixes for better retrieval
   - Processes course documents with expected format: Course Title → Course Link → Instructor → Lessons

4. **Vector Storage System** (`vector_store.py`)
   - Dual ChromaDB collections: course metadata + content chunks
   - Uses SentenceTransformer embeddings (all-MiniLM-L6-v2)
   - Supports filtered search by course name and lesson number
   - Handles semantic matching and duplicate course detection

5. **Session Management** (`session_manager.py`)
   - Maintains conversation history for context continuity
   - Configurable history length (default: 2 exchanges)
   - Session-based state management for multi-turn conversations

### Configuration System
- `config.py`: Centralized configuration using dataclasses and environment variables
- Key settings: chunk size (800), overlap (100), embedding model, API keys
- Supports development vs production environment differences

### Frontend Integration
- Static file serving through FastAPI with development cache-busting
- Real-time query processing with loading states
- Source attribution display from vector search results
- Course statistics and analytics sidebar

### Data Models (`models.py`)
- `Course`: Represents complete course with metadata and lessons
- `Lesson`: Individual lesson within a course
- `CourseChunk`: Text chunk optimized for vector storage with course/lesson context

## Development Notes

### Adding New Course Documents
- Place text files in `docs/` folder
- Follow format: Course Title → Course Link → Course Instructor → Lesson structure
- System auto-loads documents on startup and detects duplicates

### Extending Search Capabilities
- Implement new tools by extending the `Tool` abstract class in `search_tools.py`
- Register tools with `ToolManager` in `rag_system.py` initialization
- Tools automatically become available to Claude via the Anthropic tool calling API

### Vector Store Operations
- ChromaDB persists data in `./chroma_db/` directory
- Use `clear_existing=True` in `add_course_folder()` to rebuild from scratch
- Course titles serve as unique identifiers to prevent duplicates

### AI Response Tuning
- System prompt defined in `ai_generator.py` controls Claude's behavior
- Temperature set to 0 for consistent responses
- Tool usage is autonomous - Claude decides when to search based on query content
- always use uv to run the server do not use pip directly
- make sure to use uv to manage all dependencies
- use uv to run Python files