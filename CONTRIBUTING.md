# Contributing to Incident Response Platform

We welcome contributions from the security community! This guide will help you get started with contributing to our incident response platform.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Contributing Guidelines](#contributing-guidelines)
- [Code Standards](#code-standards)
- [Adding New Threat Intelligence Sources](#adding-new-threat-intelligence-sources)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- Git
- Basic knowledge of TypeScript/JavaScript, React, and Express.js

### Development Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/your-username/incident-response-platform.git
   cd incident-response-platform
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   # Edit .env with your API keys
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd ../frontend
   npm install
   npm start
   ```

4. **Verify Setup**
   - Backend: http://localhost:5000/api/health
   - Frontend: http://localhost:3000

## Contributing Guidelines

### Types of Contributions

1. **Bug Fixes** - Fix existing issues
2. **New Features** - Add new threat intelligence sources or incident response tools
3. **Documentation** - Improve docs, add examples
4. **Security Enhancements** - Improve security measures
5. **Performance Improvements** - Optimize code and queries

### Before You Start

1. Check existing [issues](../../issues) and [pull requests](../../pulls)
2. Create an issue to discuss major changes
3. Follow our code standards and architecture patterns

## Code Standards

### Backend (Node.js/Express)

- Use TypeScript for new files
- Follow RESTful API conventions
- Implement proper error handling
- Add input validation using `validator` library
- Use environment variables for configuration
- Follow existing file structure in `/backend`

### Frontend (React/TypeScript)

- Use TypeScript for all components
- Follow Material-UI design patterns
- Use proper React hooks and context
- Implement loading states and error handling
- Follow existing component structure in `/frontend/src`

### Code Style

- Use 2 spaces for indentation
- No trailing whitespace
- Use meaningful variable and function names
- Add JSDoc comments for complex functions
- Keep functions small and focused

## Adding New Threat Intelligence Sources

To add a new threat intelligence source:

1. **Backend Integration**
   ```typescript
   // In backend/services/threatAnalysis.js
   async checkNewSource(indicator) {
     try {
       const response = await axios.get(`${API_URL}/${indicator}`, {
         headers: { 'Authorization': `Bearer ${this.newSourceApiKey}` }
       });
       
       return {
         status: 'success',
         data: response.data
       };
     } catch (error) {
       return {
         status: 'error',
         error: 'New source check failed: ' + error.message
       };
     }
   }
   ```

2. **Environment Configuration**
   ```bash
   # Add to .env.example and document in README
   NEW_SOURCE_API_KEY=your-api-key
   ```

3. **Frontend Display**
   ```typescript
   // Update results display in Dashboard.tsx
   {source === 'newsource' && data.data && (
     <Typography variant="body2">
       New Source Result: {data.data.result}
     </Typography>
   )}
   ```

4. **Documentation**
   - Update README.md with new API key requirements
   - Add source-specific documentation

## Testing

### Manual Testing

1. **Authentication Flow**
   - Register new user
   - Login/logout functionality
   - Token persistence

2. **Threat Analysis**
   - Test URL analysis with known malicious/safe URLs
   - Test IP analysis with various IP addresses
   - Test hash analysis with known file hashes
   - Verify error handling for invalid inputs

3. **Settings**
   - Theme switching
   - Color customization
   - Settings persistence

### API Testing

Use tools like Postman or curl to test API endpoints:

```bash
# Health check
curl http://localhost:5000/api/health

# Authentication
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "password123"}'

# Analysis (with auth token)
curl -X POST http://localhost:5000/api/analysis/url \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"url": "https://example.com"}'
```

## Pull Request Process

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/add-new-source
   git checkout -b fix/authentication-bug
   git checkout -b docs/update-readme
   ```

2. **Make Changes**
   - Follow code standards
   - Test your changes thoroughly
   - Update documentation if needed

3. **Commit Guidelines**
   ```bash
   git commit -m "feat: add XYZ threat intelligence source"
   git commit -m "fix: resolve authentication token expiry"
   git commit -m "docs: update API documentation"
   ```

   Commit message format:
   - `feat:` new feature
   - `fix:` bug fix
   - `docs:` documentation
   - `style:` formatting
   - `refactor:` code refactoring
   - `test:` adding tests
   - `chore:` maintenance

4. **Push and Create PR**
   ```bash
   git push origin feature/add-new-source
   ```

   - Create pull request with clear description
   - Reference related issues
   - Add screenshots for UI changes
   - Wait for review and address feedback

## Security Considerations

### When Contributing

1. **Never commit sensitive data**
   - API keys, passwords, or tokens
   - Use `.env` files and `.gitignore`

2. **Validate all inputs**
   - Sanitize user inputs
   - Use proper validation libraries

3. **Follow security best practices**
   - Implement proper authentication
   - Use HTTPS in production
   - Follow OWASP guidelines

4. **Review third-party dependencies**
   - Check for known vulnerabilities
   - Keep dependencies updated

## Community

- Join discussions in [Issues](../../issues)
- Be respectful and constructive
- Help others learn and contribute
- Share your security expertise

## Questions?

- Create an issue for questions
- Check existing documentation
- Review closed issues for similar problems

Thank you for contributing to making the internet safer! 🛡️