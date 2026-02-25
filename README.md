# AI Starter Kit

<div align="center">

**Production-Grade LLM Application Framework**

*A commercial-ready starter kit for building AI-powered applications*

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green.svg)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

A modular, production-ready starter kit for building AI-powered applications using modern Python architecture with MCP-style separation (Model, Controller, Pipeline). This **AI Starter Kit** provides everything you need to quickly build, deploy, and scale AI applications with enterprise-grade features.

## ✨ Key Features

- 🚀 **Production-Ready**: Enterprise-grade features including error handling, logging, retry logic, and caching
- 🏗️ **Clean Architecture**: MCP-style separation (Model, Controller, Pipeline) for maintainability and scalability
- 🔌 **API-First**: FastAPI with automatic OpenAPI documentation and request validation
- 🧩 **Modular Pipelines**: Pre-built pipelines for chat, summarization, and document analysis
- 🔧 **Easy Extension**: Template-based system for creating custom pipelines
- ⚡ **Performance**: Built-in caching and retry mechanisms for optimal performance
- 📊 **Monitoring**: Token usage tracking and request timing middleware
- 🎯 **Type-Safe**: Full type hints throughout for better IDE support
- 📚 **Well-Documented**: Comprehensive documentation with examples and guides
- 🧪 **Tested**: Includes test scripts and verification tools

## 🏗️ Architecture

This project follows a clean architecture pattern with three main layers:

- **Model Layer**: Abstraction for LLM providers (OpenAI-compatible APIs)
- **Controller Layer**: FastAPI routes with request validation and structured responses
- **Pipeline Layer**: Modular AI processing steps with pre/post-processing

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Environment

Create `.env` file and configure your settings:

```bash
# Option 1: Use the setup script
python setup_env.py

# Option 2: Manual setup
cp .env.example .env  # if .env.example exists
```

Edit `.env` with your API keys and preferences (especially `OPENAI_API_KEY`).

### 3. Run the Application

```bash
# Option 1: Use the run script
python run.py

# Option 2: Direct uvicorn
uvicorn app.main:app --reload --port 8000
```

### 4. Test the API

Visit `http://localhost:8000/docs` for interactive API documentation.

Or test with curl:

```bash
# Health check
curl http://localhost:8000/health

# Chat endpoint
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, how are you?", "conversation_id": "test-123"}'
```

## 📁 Project Structure

```
python-startup-kit/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application entry point
│   ├── config.py               # Configuration management
│   ├── models/                 # Model layer
│   │   ├── __init__.py
│   │   └── llm_provider.py     # LLM provider abstraction
│   ├── controllers/            # Controller layer
│   │   ├── __init__.py
│   │   └── api_controller.py   # API route handlers
│   ├── pipelines/              # Pipeline layer
│   │   ├── __init__.py
│   │   ├── base_pipeline.py    # Base pipeline class
│   │   ├── chat_pipeline.py
│   │   ├── summarization_pipeline.py
│   │   ├── document_analysis_pipeline.py
│   │   └── custom_pipeline_template.py
│   ├── middleware/             # Middleware components
│   │   ├── __init__.py
│   │   ├── logging.py
│   │   ├── timing.py
│   │   └── error_handler.py
│   ├── utils/                  # Utility functions
│   │   ├── __init__.py
│   │   ├── prompt_loader.py
│   │   ├── cache.py
│   │   └── retry.py
│   └── schemas/                # Pydantic schemas
│       ├── __init__.py
│       └── requests.py
├── config/                     # Configuration files
│   ├── pipelines.yaml
│   └── models.yaml
├── prompts/                    # Prompt templates
│   ├── chat.txt
│   ├── summarization.txt
│   └── document_analysis.txt
├── tests/                      # Test scripts
│   ├── test_chat.py
│   ├── test_summarize.py
│   └── test_analyze.py
├── static/                     # Static files (optional frontend)
│   └── index.html
├── .env.example
├── requirements.txt
└── README.md
```

## 🔌 API Endpoints

### `GET /health`
Health check endpoint.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00"
}
```

### `POST /chat`
Chat with the AI model.

**Request:**
```json
{
  "message": "Hello, how are you?",
  "conversation_id": "optional-conversation-id",
  "temperature": 0.7,
  "max_tokens": 500
}
```

**Response:**
```json
{
  "response": "I'm doing well, thank you!",
  "conversation_id": "optional-conversation-id",
  "tokens_used": 15,
  "model": "gpt-3.5-turbo"
}
```

### `POST /summarize`
Summarize text content.

**Request:**
```json
{
  "text": "Long text to summarize...",
  "max_length": 100
}
```

**Response:**
```json
{
  "summary": "Summarized text...",
  "original_length": 500,
  "summary_length": 95,
  "tokens_used": 120
}
```

### `POST /analyze`
Analyze document content.

**Request:**
```json
{
  "document": "Document text to analyze...",
  "analysis_type": "sentiment"
}
```

**Response:**
```json
{
  "analysis": {
    "sentiment": "positive",
    "confidence": 0.85
  },
  "tokens_used": 200
}
```

## ⚙️ Configuration

### Environment Variables (.env)

```env
# LLM Provider Configuration
LLM_PROVIDER=openai
OPENAI_API_KEY=your-api-key-here
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-3.5-turbo

# Application Settings
APP_NAME=AI Starter Kit
APP_VERSION=1.0.0
LOG_LEVEL=INFO
ENABLE_CACHE=true
CACHE_TTL=3600

# Retry Configuration
MAX_RETRIES=3
RETRY_DELAY=1.0
```

### Pipeline Configuration (config/pipelines.yaml)

```yaml
pipelines:
  chat:
    enabled: true
    model: gpt-3.5-turbo
    temperature: 0.7
    max_tokens: 500
    
  summarization:
    enabled: true
    model: gpt-3.5-turbo
    temperature: 0.3
    max_tokens: 200
```

## 🧪 Testing

Run test scripts:

```bash
python tests/test_chat.py
python tests/test_summarize.py
python tests/test_analyze.py
```

## 📚 Documentation

- **[QUICK_START.md](QUICK_START.md)** - Get started in 5 minutes
- **[SETUP.md](SETUP.md)** - Detailed setup and configuration guide
- **[EXAMPLES.md](EXAMPLES.md)** - API usage examples (curl, Python, JavaScript)
- **[ARCHITECTURE.md](ARCHITECTURE.md)** - Architecture overview and design patterns
- **[FEATURES.md](FEATURES.md)** - Complete feature list
- **[PRODUCT_DESCRIPTION.md](PRODUCT_DESCRIPTION.md)** - Product overview and use cases
- **[CHANGELOG.md](CHANGELOG.md)** - Version history and changes

## 🔧 Extending the Project

### Adding a New Pipeline

1. Create a new pipeline class in `app/pipelines/`:

```python
from app.pipelines.base_pipeline import BasePipeline

class MyCustomPipeline(BasePipeline):
    def process(self, input_data: dict) -> dict:
        # Your processing logic
        pass
```

2. Register it in the controller
3. Add configuration in `config/pipelines.yaml`

See `app/pipelines/custom_pipeline_template.py` for a complete example.

### Adding a New LLM Provider

1. Extend `LLMProvider` in `app/models/llm_provider.py`
2. Update `get_llm_provider()` factory function
3. Add provider configuration to settings

## 🏢 About This Product

This AI Starter Kit is a production-ready framework designed to accelerate development of AI-powered applications. It represents industry best practices in building scalable, maintainable AI systems.

### Why Choose This AI Starter Kit?

- ✅ **Production-Ready**: Built with enterprise-grade features from day one
- ✅ **Modular Architecture**: Clean separation of concerns for easy maintenance
- ✅ **Fully Documented**: Comprehensive documentation and examples
- ✅ **Extensible**: Easy to customize and extend for your needs
- ✅ **Well-Tested**: Includes test scripts and verification tools
- ✅ **Modern Stack**: Built with FastAPI, Pydantic, and best practices

## 📝 License

MIT License - Copyright (c) 2024 [Your Company Name]

This software is provided for commercial sale and distribution.

This starter kit is provided as-is for use in your projects. Feel free to fork, modify, and customize to fit your needs.

## 📧 Support & Contact

For questions, support, or inquiries:

- Email: support@yourcompany.com (Update with your contact email)
- Website: https://yourcompany.com (Update with your website)

## 🤝 Contributing

We welcome contributions! If you've built something amazing with this starter kit, we'd love to hear about it. Feel free to fork and customize for your needs.
