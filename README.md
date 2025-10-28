# Incident Response Platform

A comprehensive incident response platform with threat analysis capabilities, built with Node.js backend and React frontend. This platform integrates multiple threat intelligence sources to provide security analysts with powerful tools for incident response and threat hunting.

## 🚀 Features

### Core Capabilities
- 🔐 **JWT-based Authentication** - Secure user authentication and session management
- 🔍 **Multi-source Threat Analysis** - Integration with VirusTotal, AbuseIPDB, URLVoid, and more
- 🎨 **Customizable Interface** - Themes, logos, and color schemes
- 📊 **Real-time Dashboard** - Interactive threat intelligence visualization
- 🛠️ **Extensible Architecture** - Easy integration of new threat intelligence sources
- 🐳 **Docker Deployment** - Containerized for easy deployment and scaling

### Analysis Modules
- **URL Analysis** - Malicious website detection and reputation checking
- **IP Address Analysis** - Geolocation, reputation, and abuse reports
- **File Hash Analysis** - Malware detection using MD5, SHA1, SHA256 hashes
- **Bulk Analysis** - Process multiple indicators simultaneously
- **Historical Data** - Track analysis results over time

### Security Features
- Rate limiting and request throttling
- Input validation and sanitization
- Secure API key management
- CORS protection
- Helmet.js security headers

## 🏗️ Architecture

```
┌──────────────────┐    ┌─────────────────┐    ┌──────────────────┐
│   React Frontend │────│   Express API   │────│ Threat Intel APIs│
│   (TypeScript)   │    │   (Node.js)     │    │   (External)     │
└──────────────────┘    └─────────────────┘    └──────────────────┘
         │                        │                        │
         │                        │                        │
    ┌─────────┐            ┌──────────────┐         ┌──────────────┐
    │Material │            │  JWT Auth    │         │ VirusTotal   │
    │   UI    │            │  File Storage│         │ AbuseIPDB    │
    └─────────┘            └──────────────┘         │ URLVoid      │
                                                    └──────────────┘
```

## 📋 Prerequisites

- **Node.js** 18+ 
- **npm** or **yarn**
- **Docker** (optional, for containerized deployment)
- API keys from threat intelligence providers

## 🚀 Quick Start

### Method 1: Docker Deployment (Recommended)

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/incident-response-platform.git
   cd incident-response-platform
   ```

2. **Configure environment variables**
   ```bash
   cp backend/.env.example backend/.env
   # Edit backend/.env with your API keys (see Configuration section)
   ```

3. **Deploy with Docker**
   ```bash
   docker-compose up -d
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

### Method 2: Manual Installation

1. **Backend Setup**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   # Configure your API keys in .env
   npm run dev
   ```

2. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm start
   ```

3. **Verify Installation**
   - Backend health check: http://localhost:5000/api/health
   - Frontend application: http://localhost:3000

## ⚙️ Configuration

### Required API Keys

Create a `backend/.env` file with the following configuration:

```bash
# Server Configuration
PORT=5000
NODE_ENV=development
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=24h
CORS_ORIGIN=http://localhost:3000

# Threat Intelligence API Keys
VIRUSTOTAL_API_KEY=your-virustotal-api-key
ABUSEIPDB_API_KEY=your-abuseipdb-api-key
URLVOID_API_KEY=your-urlvoid-api-key
```

### Obtaining API Keys

1. **VirusTotal** ([Get API Key](https://www.virustotal.com/gui/join-us))
   - Free tier: 1,000 requests/day
   - Required for URL and file hash analysis

2. **AbuseIPDB** ([Get API Key](https://www.abuseipdb.com/api))
   - Free tier: 1,000 requests/day
   - Required for IP reputation checking

3. **URLVoid** ([Get API Key](https://www.urlvoid.com/api/))
   - Free tier: 1,000 requests/month
   - Additional URL reputation data

## 📚 API Documentation

### Authentication Endpoints

```bash
POST /api/auth/register
POST /api/auth/login
GET /api/auth/me
POST /api/auth/logout
```

### Analysis Endpoints

```bash
POST /api/analysis/url      # Analyze URLs
POST /api/analysis/ip       # Analyze IP addresses  
POST /api/analysis/hash     # Analyze file hashes
POST /api/analysis/bulk     # Bulk analysis
```

### Settings Endpoints

```bash
GET /api/settings           # Get user settings
PUT /api/settings           # Update settings
POST /api/settings/reset    # Reset to defaults
```

### Example API Usage

```bash
# Register a new user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "analyst", "email": "analyst@company.com", "password": "securepassword"}'

# Analyze a URL
curl -X POST http://localhost:5000/api/analysis/url \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"url": "https://suspicious-website.com"}'
```

## 🧪 Testing

### Manual Testing Checklist

- [ ] User registration and login
- [ ] URL analysis with known malicious/safe URLs
- [ ] IP analysis with various IP addresses
- [ ] Hash analysis with known file hashes
- [ ] Settings customization (theme, colors)
- [ ] Bulk analysis functionality
- [ ] Error handling for invalid inputs

### Test URLs and Indicators

```bash
# Safe test URL
https://www.google.com

# Test IP (Google DNS)
8.8.8.8

# Test hash (EICAR test file)
275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f
```

## 🔒 Security Considerations

### Best Practices Implemented

- **Input Validation**: All user inputs are validated and sanitized
- **Rate Limiting**: API endpoints are rate-limited to prevent abuse
- **JWT Security**: Secure token generation and validation
- **CORS Protection**: Configured for specific origins
- **Helmet.js**: Security headers for Express application
- **Environment Variables**: Sensitive data stored in environment variables

### Deployment Security

- Change default JWT secret in production
- Use HTTPS in production environments
- Regularly update dependencies
- Monitor API key usage and quotas
- Implement proper logging and monitoring

## 🤝 Contributing

We welcome contributions from the security community! Here's how to get involved:

1. **Read** [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines
2. **Fork** the repository
3. **Create** a feature branch
4. **Make** your changes
5. **Test** thoroughly
6. **Submit** a pull request

### Areas for Contribution

- 🔌 **New Threat Intelligence Sources** - Integrate additional APIs
- 🛠️ **Analysis Modules** - Add new types of security analysis
- 🎨 **UI/UX Improvements** - Enhance the user interface
- 📖 **Documentation** - Improve guides and examples
- 🧪 **Testing** - Add automated tests
- 🚀 **Performance** - Optimize application performance

## 📊 Roadmap

### Planned Features

- [ ] **Database Integration** - PostgreSQL/MongoDB support
- [ ] **Advanced Analytics** - Trend analysis and reporting
- [ ] **Case Management** - Incident tracking and workflow
- [ ] **Team Collaboration** - Multi-user workspace features
- [ ] **API Rate Limiting** - Advanced quota management
- [ ] **Webhook Integration** - Real-time notifications
- [ ] **Advanced Search** - Historical data querying
- [ ] **Export Functionality** - PDF/CSV report generation

## 🐛 Troubleshooting

### Common Issues

1. **API Key Errors**
   - Verify API keys are correctly set in `.env`
   - Check API key quotas haven't been exceeded
   - Ensure API keys have necessary permissions

2. **CORS Issues**
   - Update `CORS_ORIGIN` in backend `.env`
   - Check frontend URL matches CORS configuration

3. **Docker Issues**
   - Ensure ports 3000 and 5000 are available
   - Check Docker and docker-compose are installed
   - Verify `.env` file exists in backend directory

4. **Authentication Problems**
   - Clear browser localStorage/cookies
   - Check JWT_SECRET is properly configured
   - Verify token hasn't expired

## 📞 Support

- 🐛 **Bug Reports**: [GitHub Issues](../../issues)
- 💡 **Feature Requests**: [GitHub Issues](../../issues)
- 📚 **Documentation**: [Wiki](../../wiki)
- 💬 **Discussions**: [GitHub Discussions](../../discussions)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **VirusTotal** - Malware and URL analysis
- **AbuseIPDB** - IP reputation data
- **URLVoid** - Website reputation checking
- **Material-UI** - React component library
- **Express.js** - Web application framework
- **React** - Frontend framework

---

**Made with ❤️ for the cybersecurity community**

*Help make the internet safer, one threat at a time.* 🛡️