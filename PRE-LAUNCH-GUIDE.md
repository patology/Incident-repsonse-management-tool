# Pre-Launch Guide: Incident Response Platform

## Executive Summary

This document provides comprehensive guidance for deploying and launching the Incident Response Platform - a cybersecurity tool designed for defensive threat analysis and incident response operations. The platform integrates multiple threat intelligence sources to provide security analysts with powerful investigative capabilities.

## 🎯 Platform Capabilities

### Core Analysis Functions
- **URL Analysis** - Detect malicious websites and check URL reputation
- **IP Address Analysis** - Geolocation, reputation scoring, and abuse reports  
- **File Hash Analysis** - Malware detection using MD5, SHA1, SHA256 hashes
- **Bulk Processing** - Analyze multiple indicators simultaneously
- **Historical Tracking** - Maintain analysis history and trends

### Security Features
- JWT-based authentication with secure session management
- Rate limiting and request throttling (100 requests/15min default)
- Input validation and sanitization for all user inputs
- CORS protection with configurable origins
- Helmet.js security headers implementation
- Secure API key management through environment variables

## 🚀 Pre-Launch Checklist

### 1. Environment Setup ✅

#### Production Server Requirements
- [ ] **Operating System**: Linux (Ubuntu 20.04+ recommended) or Docker-compatible environment
- [ ] **Node.js**: Version 18+ installed
- [ ] **Memory**: Minimum 2GB RAM (4GB+ recommended)
- [ ] **Storage**: Minimum 10GB free space
- [ ] **Network**: Ports 80, 443, 5000, 3000 available
- [ ] **SSL Certificate**: Valid TLS certificate for HTTPS (production)

#### Docker Prerequisites (Recommended)
- [ ] Docker Engine 20.10+
- [ ] Docker Compose 2.0+
- [ ] Sufficient disk space for container images (~1GB)

### 2. API Keys and External Services 🔑

#### Required Threat Intelligence APIs
- [ ] **VirusTotal API Key** 
  - Sign up at: https://www.virustotal.com/gui/join-us
  - Free tier: 1,000 requests/day
  - Supports: URL analysis, file hash analysis, IP analysis
  
- [ ] **AbuseIPDB API Key**
  - Sign up at: https://www.abuseipdb.com/api
  - Free tier: 1,000 requests/day  
  - Supports: IP reputation and abuse reporting data

#### Optional Enhanced Sources
- [ ] **URLVoid API Key**
  - Sign up at: https://www.urlvoid.com/api/
  - Free tier: 1,000 requests/month
  - Provides additional URL reputation data

### 3. Security Configuration 🔒

#### Environment Variables Setup
Create `backend/.env` with the following configuration:

```bash
# Server Configuration
NODE_ENV=production
PORT=5000
CORS_ORIGIN=https://your-domain.com
JWT_SECRET=generate-secure-random-string-64-chars-minimum
JWT_EXPIRES_IN=24h

# Threat Intelligence API Keys
VIRUSTOTAL_API_KEY=your-virustotal-api-key-here
ABUSEIPDB_API_KEY=your-abuseipdb-api-key-here
URLVOID_API_KEY=your-urlvoid-api-key-here

# Optional: Rate Limiting (default values shown)
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

#### Security Checklist
- [ ] **JWT Secret**: Generate cryptographically secure random string (minimum 64 characters)
- [ ] **API Keys**: Verify all API keys are valid and have sufficient quotas
- [ ] **CORS Origin**: Set to your production domain (never use '*' in production)
- [ ] **HTTPS**: Ensure TLS certificate is configured for production deployment
- [ ] **Firewall**: Configure firewall to only allow necessary ports (80, 443, SSH)
- [ ] **Access Logs**: Enable comprehensive logging for security monitoring

### 4. Deployment Process 🏗️

#### Option A: Docker Deployment (Recommended)

1. **Clone Repository**
   ```bash
   git clone https://github.com/your-username/incident-response-platform.git
   cd incident-response-platform
   ```

2. **Configure Environment**
   ```bash
   cp backend/.env.example backend/.env
   # Edit backend/.env with your production values
   ```

3. **Deploy Services**
   ```bash
   docker-compose up -d
   ```

4. **Verify Deployment**
   ```bash
   curl -k https://your-domain/api/health
   # Expected response: {"status":"healthy","timestamp":"...","version":"1.0.0"}
   ```

#### Option B: Manual Deployment

1. **Backend Setup**
   ```bash
   cd backend
   npm ci --production
   cp .env.example .env
   # Configure .env file
   npm start
   ```

2. **Frontend Setup**
   ```bash
   cd frontend
   npm ci --production
   npm run build
   # Configure web server (nginx/apache) to serve build files
   ```

### 5. Testing and Validation 🧪

#### Functional Testing Checklist
- [ ] **Authentication Flow**
  - [ ] User registration with valid email/password
  - [ ] User login with correct credentials
  - [ ] JWT token generation and validation
  - [ ] Session persistence across browser sessions
  - [ ] Logout functionality

- [ ] **Threat Analysis Testing**
  - [ ] URL Analysis: Test with known safe URL (https://google.com)
  - [ ] URL Analysis: Test with EICAR test URL if available
  - [ ] IP Analysis: Test with public IP (8.8.8.8 - Google DNS)
  - [ ] Hash Analysis: Test with EICAR test hash (275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f)
  - [ ] Bulk Analysis: Test with multiple indicators
  - [ ] Error Handling: Test with invalid inputs

- [ ] **Performance Testing**
  - [ ] Rate limiting behavior (100 requests in 15 minutes)
  - [ ] Response times under normal load
  - [ ] Memory usage monitoring
  - [ ] API quota consumption tracking

#### Security Testing
- [ ] **Input Validation**
  - [ ] SQL injection attempts (should be blocked)
  - [ ] XSS attempts (should be sanitized)
  - [ ] Malformed requests (should return proper errors)
  
- [ ] **Authentication Security**
  - [ ] JWT token tampering (should be rejected)
  - [ ] Expired token handling
  - [ ] Unauthorized endpoint access (should return 401)

### 6. Monitoring and Maintenance 📊

#### Production Monitoring Setup
- [ ] **Application Logs**
  ```bash
  # Monitor application logs
  docker-compose logs -f backend
  docker-compose logs -f frontend
  ```

- [ ] **Health Checks**
  - Setup automated health check monitoring (every 5 minutes)
  - Monitor API response times and error rates
  - Track external API quota usage

- [ ] **Security Monitoring**
  - Monitor authentication failures
  - Track rate limiting violations
  - Log and alert on suspicious analysis patterns

#### Maintenance Procedures
- [ ] **Regular Updates**
  - Monthly security updates for dependencies
  - Quarterly review of threat intelligence sources
  - API key rotation (annually or as needed)

- [ ] **Backup Procedures**
  - User data backup (if persistent storage implemented)
  - Configuration backup (environment files)
  - SSL certificate renewal procedures

## 🔧 Operational Procedures

### User Management
- **Registration**: Users self-register with email verification
- **Password Policy**: Minimum 8 characters (configurable)
- **Session Management**: 24-hour JWT token expiration (configurable)

### Analysis Workflow
1. **Authentication**: Users must be logged in to access analysis features
2. **Input Validation**: All indicators are validated before processing
3. **Multi-Source Analysis**: Results aggregated from multiple threat intelligence APIs
4. **Result Presentation**: Consolidated results with source attribution
5. **Error Handling**: Graceful degradation when external APIs are unavailable

### Rate Limiting
- **Global Limit**: 100 requests per 15-minute window per IP
- **Authentication Required**: All analysis endpoints require valid JWT token
- **API Quotas**: Respects external API provider quotas and limitations

## 📋 Common Issues and Solutions

### Issue: API Keys Not Working
**Symptoms**: Analysis requests return errors or empty results
**Solutions**:
- Verify API keys are correctly set in backend/.env
- Check API key quotas haven't been exceeded
- Test API keys directly with provider documentation
- Ensure API keys have necessary permissions

### Issue: CORS Errors
**Symptoms**: Frontend cannot connect to backend API
**Solutions**:
- Update CORS_ORIGIN in backend/.env to match frontend URL
- Ensure frontend is accessing correct backend URL
- Check for typos in domain configuration

### Issue: Authentication Problems  
**Symptoms**: Users cannot login or tokens expire immediately
**Solutions**:
- Verify JWT_SECRET is properly set and consistent
- Check JWT_EXPIRES_IN configuration
- Clear browser localStorage and cookies for testing
- Verify server time synchronization

### Issue: Docker Deployment Failures
**Symptoms**: Containers fail to start or connect
**Solutions**:
- Ensure ports 3000 and 5000 are available
- Verify backend/.env file exists and is properly configured
- Check Docker logs: `docker-compose logs backend frontend`
- Ensure sufficient disk space and memory

## 📈 Performance Optimization

### Backend Optimization
- Implement Redis caching for frequently accessed threat intelligence data
- Add database connection pooling when persistent storage is added
- Configure proper logging levels for production (ERROR/WARN only)
- Implement request compression for large payloads

### Frontend Optimization  
- Enable production build optimizations (already configured in webpack)
- Implement lazy loading for dashboard components
- Add service worker for offline capability
- Optimize Material-UI bundle size with tree shaking

## 🚨 Security Considerations

### Production Security Hardening
1. **Server Hardening**
   - Disable unnecessary services and ports
   - Configure fail2ban for SSH protection
   - Regular security updates for OS and dependencies
   - Use non-root user for application processes

2. **Application Security**
   - Regular dependency vulnerability scanning
   - API key rotation procedures
   - Security header configuration (already implemented with Helmet.js)
   - Input validation and output encoding

3. **Network Security**
   - Use HTTPS only in production
   - Configure proper firewall rules
   - Implement reverse proxy (nginx/Apache) for additional security
   - Regular SSL certificate renewal

## 📞 Support and Escalation

### Technical Issues
- Check application logs first: `docker-compose logs`
- Review this guide for common issues
- Check external API status pages for service outages
- Verify configuration against .env.example template

### Security Incidents
- Immediately check access logs for suspicious activity
- Review recent analysis requests for malicious indicators
- Check for unauthorized authentication attempts
- Document and report any security incidents according to organizational procedures

---

## 📋 Final Launch Checklist

Before going live, ensure ALL items below are completed:

- [ ] All API keys obtained and configured
- [ ] JWT_SECRET generated and set to secure random value
- [ ] CORS_ORIGIN set to production domain (never '*')
- [ ] HTTPS certificate installed and configured
- [ ] All functional tests passing
- [ ] Security tests completed
- [ ] Monitoring systems configured
- [ ] Backup procedures established
- [ ] Documentation reviewed and accessible to operations team
- [ ] Incident response procedures documented
- [ ] User training materials prepared (if needed)

**🎉 Platform Ready for Launch!**

*This incident response platform is designed for defensive cybersecurity purposes only. Use responsibly and in accordance with your organization's security policies and applicable laws.*