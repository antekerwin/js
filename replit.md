# YAPS Content Generator

## Overview

A Flask-based web application designed to help users maximize their YAPS (Yet Another Points System) scores on crypto Twitter. The tool generates AI-powered content optimized for the YAPS scoring algorithm, which evaluates crypto-related tweets based on content quality, smart follower engagement, and semantic analysis. The application integrates with OpenAI's API to generate strategic Twitter content and includes on-chain schema analysis tools to reverse-engineer YAPS scoring patterns from blockchain attestations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Single-Page Application with Tab Navigation**
- Pure HTML/CSS/JavaScript implementation without heavy frameworks
- Two-tab interface: "Content Generator" and "Content Analyzer"
- Gradient purple-themed UI (Segoe UI font family)
- Responsive design with mobile-first approach
- Real-time project data fetching from Kaito.ai
- Client-side form validation and state management

**Design Pattern**: Traditional server-rendered templates with progressive enhancement. The application uses Flask's Jinja2 templating engine to serve `templates/index.html`, which contains all frontend logic inline.

### Backend Architecture

**Flask Web Framework (Python 3.x)**
- Serverless deployment model optimized for Vercel
- RESTful API design with JSON responses
- Two main route handlers:
  - `GET /` - Serves the main HTML interface
  - `POST /generate` - Processes content generation requests via OpenAI API

**Key Architectural Decision**: Dual entry points (`app.py` and `api/index.py`) to support both local development and Vercel serverless functions. The `vercel.json` configuration routes all traffic to `index.py` in production.

**Content Generation Strategy**:
- Template-based prompt system with 4 predefined styles:
  - Data-Driven (📊): Metrics and analytics focus
  - Competitive Edge (🎯): Competitor comparison
  - Bold Prediction (💡): Trend analysis
  - Custom Request (✏️): Free-form generation
- Each template includes YAPS-specific rules (30% crypto relevance, 50% smart follower engagement, 20% semantic analysis)
- Anti-pattern guards against keyword stuffing and generic content

### Data Storage

**No Traditional Database**
- Stateless application design with no persistent storage
- All data fetched dynamically from external APIs
- Session state managed client-side

**Rationale**: The application focuses on content generation rather than user data management. Historical content or user analytics are not stored, making a database unnecessary. Future scaling may require adding PostgreSQL for user preferences or generated content history.

### Authentication & Authorization

**No Authentication Required**
- Public-facing tool with no user accounts
- API key security handled via environment variables (`OPENAI_API_KEY`)

**Security Model**: OpenAI API key stored server-side only, never exposed to client. All sensitive operations happen in backend routes.

## External Dependencies

### Third-Party APIs

**OpenAI API (v2.0.1)**
- Primary content generation engine
- GPT model integration for crypto-optimized tweet generation
- Requires API key configuration in environment variables
- Error handling for rate limits and API failures

**Kaito.ai Pre-TGE Endpoint**
- Real-time crypto project mindshare data
- Scrapes HTML content to extract trending projects (Momentum, Limitless, Polymarket, Sentient, etc.)
- Fallback mechanism with hardcoded top projects if API fails
- Pattern matching for 20+ supported crypto projects

**Base Network GraphQL API (base.easscan.org)**
- On-chain attestation querying for YAPS schema analysis
- Used by auxiliary Python scripts for reverse-engineering scoring algorithm
- Schema UIDs tracked: `0xcb66276cf243e78fad68dd5e633f7bb56814b49ac9a91256615340591577a0e8` (Schema #525)
- Not directly used in production web app, but supports research/development

### Deployment Platform

**Vercel Serverless Functions**
- Python runtime (`@vercel/python` builder)
- Environment variable management for API keys
- Automatic redeployment on GitHub pushes
- Regional edge deployment for low latency

### Python Package Dependencies

**Core Libraries**:
- `flask==3.1.2` - Web framework
- `openai==2.0.1` - AI content generation
- `requests==2.31.0` - HTTP client for external APIs

**Deployment Configuration**: `requirements.txt` specifies exact versions for reproducible builds. Vercel automatically installs dependencies during build phase.

### Development & Research Tools

**GraphQL Client Scripts** (Not in production):
- `analyze_yaps_algorithm.py` - Attestation pattern analysis
- `check_my_yaps.py` - User score verification
- `query_yaps_schemas.py` - Schema structure exploration
- `yaps_scoring_parameters.py` - Documented scoring logic

These scripts represent research into the YAPS algorithm to inform prompt engineering strategies, but are not executed in the deployed application.