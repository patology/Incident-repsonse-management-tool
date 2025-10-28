# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Architecture Overview

This is a **cybersecurity incident response platform** with a microservices architecture:

- **Backend**: Node.js/Express API server providing JWT authentication and threat intelligence analysis
- **Frontend**: React TypeScript SPA with Material-UI components
- **External APIs**: Integrates with VirusTotal, AbuseIPDB, and URLVoid for threat analysis
- **Deployment**: Docker containerized with docker-compose orchestration

### Key Components

**Backend (`/backend/`)**:
- `server.js` - Express server with security middleware (helmet, CORS, rate limiting)
- `services/threatAnalysis.js` - Core threat intelligence service integrating multiple APIs
- `routes/` - API endpoints for auth, analysis, and settings
- `models/User.js` - User authentication model
- `middleware/auth.js` - JWT authentication middleware

**Frontend (`/frontend/src/`)**:
- `App.tsx` - Main application with routing and Material-UI theming
- `contexts/AuthContext.tsx` - Global authentication state management
- `components/Layout.tsx` - Main application layout wrapper
- `pages/Dashboard.tsx` - Primary analysis interface
- `services/api.ts` - Centralized API client for backend communication

**Architecture Pattern**: The frontend communicates exclusively through the backend API, which acts as a proxy to external threat intelligence services, providing consistent error handling and rate limiting.

## Common Development Commands

### Backend Development
```bash
cd backend
npm install                    # Install dependencies
cp .env.example .env          # Copy environment template
npm run dev                   # Start development server with nodemon
npm start                     # Start production server
```

### Frontend Development
```bash
cd frontend
npm install                   # Install dependencies
npm start                     # Start webpack dev server (port 3000)
npm run build                 # Build production bundle
```

### Docker Development
```bash
docker-compose up -d          # Start both services in containers
docker-compose down           # Stop all services
docker-compose logs backend   # View backend logs
docker-compose logs frontend  # View frontend logs
```

### API Testing
```bash
# Health check
curl http://localhost:5000/api/health

# Test authentication
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "test", "email": "test@example.com", "password": "password123"}'
```

## Configuration Requirements

**Critical**: This application requires API keys from external threat intelligence providers:

1. **VirusTotal API Key** - Required for URL and file hash analysis
2. **AbuseIPDB API Key** - Required for IP reputation checking  
3. **URLVoid API Key** - Optional additional URL reputation data

Configure in `backend/.env`:
```bash
VIRUSTOTAL_API_KEY=your-virustotal-api-key
ABUSEIPDB_API_KEY=your-abuseipdb-api-key
URLVOID_API_KEY=your-urlvoid-api-key
JWT_SECRET=secure-random-string-for-production
```

## Code Patterns and Conventions

### Backend Patterns
- **Error Handling**: All external API calls wrapped in try-catch with consistent error response format
- **Authentication**: JWT tokens required for all analysis endpoints, validated via middleware
- **Rate Limiting**: Global rate limiting (100 requests/15min) plus individual API quotas
- **Input Validation**: Using `validator` library for email/URL validation

### Frontend Patterns  
- **State Management**: React Context for auth state, local component state for UI
- **API Integration**: Centralized axios client with authentication headers
- **Routing**: React Router with protected routes requiring authentication
- **UI Components**: Material-UI components with consistent theming

### Security Implementation
- **Input Sanitization**: All user inputs validated before processing
- **CORS**: Configured for specific origins only
- **Headers**: Helmet.js security headers applied
- **Authentication**: Secure JWT implementation with expiration

## External API Integration

The threat analysis service (`backend/services/threatAnalysis.js`) implements a consistent pattern for external API integration:

1. **API Client Initialization**: API keys loaded from environment variables
2. **Error Handling**: Graceful degradation when APIs are unavailable
3. **Response Formatting**: Standardized response structure across all sources
4. **Rate Limiting**: Respects external API quotas and implements timeouts

When adding new threat intelligence sources, follow the existing pattern in `ThreatAnalysisService` class.

## Testing Strategy

Currently uses manual testing approach. Key test scenarios:
- User registration and authentication flow
- URL/IP/Hash analysis with known indicators
- Settings persistence and theme switching
- Error handling for invalid inputs and API failures
- Rate limiting behavior

Use the test indicators documented in README.md for consistent testing.