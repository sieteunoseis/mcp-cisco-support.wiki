# 🌐 Cisco Support MCP Server Wiki

Welcome to the comprehensive documentation hub for the **Cisco Support MCP Server** - a production-ready TypeScript MCP (Model Context Protocol) server providing access to multiple Cisco Support APIs.

## 🚀 Quick Start

New to the project? Start here:

1. **[Quick Installation Guide](https://github.com/sieteunoseis/mcp-cisco-support#quick-start)** - Get up and running in minutes
2. **[Available Tools](Available-Tools)** - See all 33 MCP tools across 6 Cisco APIs
3. **[Advanced Configuration](Advanced-Configuration)** - Environment variables and deployment options

## 📊 Project Status

**✅ 6/8 Cisco APIs Implemented (75%)**
- **33 Total Tools** across Bug, Case, EoX, PSIRT, Product, and Software APIs
- **Production Ready** with comprehensive security and testing
- **Multi-Transport Support** - stdio (Claude Desktop) and HTTP (remote server)

## 🛠️ Core Documentation

### 🔧 Setup & Configuration
- **[Advanced Configuration](Advanced-Configuration)** - Environment variables, Claude Desktop integration, API configurations
- **[Security Guide](Security-Guide)** - Authentication, Bearer tokens, security best practices
- **[Docker Deployment](Docker-Deployment)** - Containerized deployment with production configurations

### 🔍 API & Tools
- **[Available Tools](Available-Tools)** - Complete reference for all 33 MCP tools with JSON-RPC examples
- **[MCP Prompts](MCP-Prompts)** - 5 specialized prompts for guided Cisco support workflows
- **[SSE Integration](SSE-Integration)** - Server-Sent Events and real-time communication

### 🧪 Development & Testing
- **[Development Guide](Development-Guide)** - Architecture, contributing, adding new APIs
- **[Testing Framework](Testing-Framework)** - Jest-based testing with mocks and integration tests
- **[Troubleshooting Guide](Troubleshooting-Guide)** - Common issues, debugging, and solutions

## 🎯 Use Cases

### 👨‍💻 **Support Engineers**
- Search and analyze Cisco bugs across products
- Investigate security vulnerabilities (PSIRT)
- Plan software upgrades and maintenance
- Track product lifecycle and end-of-life notifications

### 🏢 **Network Administrators**  
- Monitor product security advisories
- Plan hardware refresh cycles
- Validate software compatibility
- Research known issues before deployments

### 🔬 **Developers & Integrators**
- Integrate Cisco Support APIs into workflows
- Build custom automation with MCP tools
- Access real-time support data via SSE
- Extend server with additional APIs

## 🌟 Key Features

- **🔐 Secure Authentication** - OAuth2 with Cisco APIs, Bearer token protection for HTTP
- **⚡ Real-time Updates** - Server-Sent Events for live data streaming
- **🧪 Comprehensive Testing** - 38+ passing tests with full coverage
- **🐳 Container Ready** - Docker deployment with health checks
- **📱 Multi-Platform** - Works with Claude Desktop, MCP Inspector, N8N, and custom clients
- **🔄 Auto-refresh** - Automatic token management and error recovery

## 📈 API Implementation Status

| API | Status | Tools | Description |
|-----|--------|-------|-------------|
| **Bug** | ✅ Complete | 8 tools | Bug search, details, product-specific queries |
| **Case** | ✅ Complete | 4 tools | Support case management and operations |
| **EoX** | ✅ Complete | 4 tools | End-of-Life/Sale information and lifecycle planning |
| **PSIRT** | ✅ Complete | 8 tools | Security vulnerability data and advisories |
| **Product** | ✅ Complete | 3 tools | Product details and specifications |
| **Software** | ✅ Complete | 6 tools | Software suggestions and upgrade recommendations |
| **Serial** | 🔄 Planned | 0 tools | Serial number to product mapping |
| **RMA** | 🔄 Planned | 0 tools | Return Merchandise Authorization |

## 🚨 Need Help?

- **Issues?** Check the **[Troubleshooting Guide](Troubleshooting-Guide)**
- **Questions?** Review the **[FAQ sections](Troubleshooting-Guide#frequently-asked-questions)** in our guides
- **Bugs?** Report at [GitHub Issues](https://github.com/sieteunoseis/mcp-cisco-support/issues)
- **Feature Requests?** See our [Development Roadmap](Development-Guide#development-roadmap)

## 🤝 Contributing

Want to contribute? Check out our **[Development Guide](Development-Guide)** for:
- Project architecture and patterns
- Adding new Cisco APIs
- Testing procedures
- Code contribution guidelines

---

**📚 This wiki contains over 3,000 lines of documentation** covering everything from basic setup to advanced development. Use the navigation above to find exactly what you need!

*Last updated: $(date '+%Y-%m-%d')*