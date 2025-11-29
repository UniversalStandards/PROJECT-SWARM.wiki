# Welcome to PROJECT-SWARM Wiki

![PROJECT-SWARM Banner](https://img.shields.io/badge/PROJECT-SWARM-blue?style=for-the-badge)
[![Deploy to Cloudflare](https://img.shields.io/badge/Deploy-Cloudflare-orange)](./Cloudflare-Deployment)
[![Deploy to GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue)](./GitHub-Pages-Deployment)
[![Self-Hosted](https://img.shields.io/badge/Deploy-Self%20Hosted-green)](./Self-Hosted-Deployment)

**PROJECT-SWARM** is a comprehensive AI Workflow Orchestration Platform that enables you to build, execute, and monitor multi-agent AI workflows through an intuitive visual drag-and-drop interface.

---

## 🚀 Quick Navigation

### Getting Started
- **[Quick Start Guide](./Quick-Start)** - Get up and running in 5 minutes
- **[Installation](./Installation)** - Detailed installation instructions
- **[Architecture Overview](./Architecture)** - Understanding the system architecture
- **[Configuration](./Configuration)** - Environment setup and configuration

### Core Features
- **[Workflow Builder](./Workflow-Builder)** - Visual workflow creation and editing
- **[AI Provider Integration](./AI-Providers)** - OpenAI, Anthropic, Google Gemini support
- **[Workflow Execution](./Workflow-Execution)** - Running and monitoring workflows
- **[Cost Tracking](./Cost-Tracking)** - Monitor AI API costs and usage

### Advanced Features
- **[Scheduling & Automation](./Scheduling-Automation)** - Cron schedules and webhook triggers
- **[Version Control](./Version-Control)** - Git-like workflow versioning
- **[Analytics Dashboard](./Analytics-Dashboard)** - Visualize costs, usage, and performance
- **[Import/Export](./Import-Export)** - Share workflows as JSON files

### Deployment
- **[Multi-Platform Deployment](./Multi-Platform-Deployment)** - Master deployment guide
- **[Cloudflare Deployment](./Cloudflare-Deployment)** - Pages + Workers deployment
- **[GitHub Pages Deployment](./GitHub-Pages-Deployment)** - Static hosting setup
- **[Self-Hosted Deployment](./Self-Hosted-Deployment)** - Windows Server & Amazon Linux

### Reference
- **[API Documentation](./API-Documentation)** - REST API reference
- **[Database Schema](./Database-Schema)** - PostgreSQL schema reference
- **[Keyboard Shortcuts](./Keyboard-Shortcuts)** - Productivity shortcuts
- **[Troubleshooting](./Troubleshooting)** - Common issues and solutions

---

## 📋 What is PROJECT-SWARM?

PROJECT-SWARM is a full-stack platform designed to orchestrate complex AI workflows involving multiple AI agents. It provides:

### Core Capabilities
- 🎨 **Visual Workflow Builder** - Intuitive drag-and-drop interface powered by ReactFlow
- 🤖 **Multi-AI Provider Support** - Seamlessly integrate OpenAI, Anthropic Claude, and Google Gemini
- 🔄 **Workflow Orchestration** - Execute complex multi-agent workflows with intelligent context passing
- 📊 **Real-time Monitoring** - Track execution progress, logs, and metrics in real-time
- 💰 **Cost Tracking** - Comprehensive monitoring of AI API costs by workflow, provider, and model

### Advanced Features
- ⏱️ **Scheduled Executions** - Run workflows automatically on cron schedules
- 🪝 **Webhook Triggers** - Trigger workflows via HTTP webhooks for event-driven automation
- 📦 **Version Control** - Git-like versioning system with commit messages and rollback
- 📤 **Import/Export** - Share workflows as JSON files with complete metadata
- 🧪 **Testing & Debugging** - Dry runs, execution history, and comprehensive error tracking
- 📈 **Analytics Dashboard** - Rich visualizations for costs, usage, and performance metrics

### Productivity Features
- ⌨️ **Keyboard Shortcuts** - Efficient workflow editing with comprehensive hotkeys
- 📐 **Auto-Layout Algorithms** - Hierarchical, force-directed, and grid layouts
- 🔲 **Grid Snapping** - Align nodes to grid for clean, professional workflows
- 🗺️ **Minimap Navigation** - Bird's-eye view for navigating large workflows
- 🔍 **Search & Filter** - Quickly find workflows by name, description, or tags

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                  PROJECT-SWARM                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Frontend (React + Vite)    Backend (Express API)  │
│  ├─ Workflow Builder        ├─ REST API            │
│  ├─ ReactFlow               ├─ AI Orchestration    │
│  ├─ TailwindCSS             ├─ Scheduling          │
│  └─ dist/public/            └─ dist/index.js       │
│                                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Database: PostgreSQL (Neon, Supabase, or Self)    │
│  AI Providers: OpenAI, Anthropic, Google Gemini    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Tech Stack
- **Frontend**: React 18, TypeScript, Vite, ReactFlow, TailwindCSS, shadcn/ui
- **Backend**: Node.js 22, Express, TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **AI Providers**: OpenAI, Anthropic Claude, Google Gemini
- **Deployment**: Cloudflare Pages/Workers, GitHub Pages, Self-Hosted

---

## 🌐 Deployment Options

PROJECT-SWARM supports multiple deployment platforms to fit your needs:

| Platform | Type | Auto-Deploy | Cost | Best For |
|----------|------|-------------|------|----------|
| **Cloudflare Pages + Workers** | Full-Stack | ✅ | $0-20/mo | Production (global CDN) |
| **GitHub Pages** | Frontend | ✅ | $0 | Staging/Demo |
| **Windows Server 2025** | Full-Stack | Manual | $50-200/mo | Corporate/Internal |
| **Amazon Linux (EC2)** | Full-Stack | Script | $10-50/mo | Cloud/Backup |

### Recommended: Cloudflare Pages + Workers
- ⚡ Edge computing in 300+ locations (<50ms latency worldwide)
- 📈 Auto-scaling (handles any traffic spike)
- 💰 Cost-effective (generous free tier, pay-per-use)
- 🔧 Zero maintenance (fully managed)
- 🚀 Instant deploys (<30 seconds)

---

## 📊 Feature Overview

### ✅ Currently Implemented (40+ Features)

#### Workflow Management
- Visual drag-and-drop workflow builder
- Multiple AI provider support (OpenAI, Anthropic, Google Gemini)
- Custom agent configuration (system prompts, temperature, max tokens)
- Connection validation and cycle prevention
- Auto-layout algorithms (hierarchical, force-directed, grid)
- Grid snapping and minimap navigation

#### Execution & Monitoring
- Multi-agent workflow orchestration
- Context passing between agents
- Execution history tracking
- Real-time execution logs
- Graceful error handling and reporting

#### Versioning & Collaboration
- Git-like workflow versioning
- Commit messages and version restore
- Version comparison
- Workflow import/export (JSON)
- Workflow templates and bulk export

#### Automation
- Cron-based scheduled executions
- HTTP webhook triggers
- Webhook management (create, regenerate, test)
- Schedule management (enable/disable, view next runs)

#### Analytics & Cost Management
- Cost tracking by workflow, provider, and model
- Cost analytics dashboard with visualizations
- Usage analytics (token usage by provider/model)
- Export reports (CSV format)
- Execution metrics (success rates, duration, error rates)

#### Developer Experience
- Comprehensive keyboard shortcuts
- Copy/paste nodes
- Undo/redo functionality
- Workflow search and filtering
- Workflow categories and organization

#### Security
- Replit Auth integration
- Secure session management
- API key encryption and management
- User isolation (private workflows)

### 🎯 Roadmap (50+ Planned Features)

#### High Priority
- Multi-user collaboration with real-time editing
- Advanced error recovery (retries, fallbacks, circuit breakers)
- Rate limiting and throttling
- Enhanced testing (dry runs, mocks, unit tests)
- Conditional logic and branching (if/then/else, loops)
- Integration marketplace (Slack, GitHub, Gmail, etc.)

#### Medium Priority
- Advanced scheduling (time zones, complex patterns)
- Data persistence and state management
- Workflow templates marketplace
- Performance optimization
- Advanced monitoring and alerting
- Custom node SDK

See **[Features Roadmap](./Features-Roadmap)** for complete details.

---

## 🚀 Quick Start

### Prerequisites
- Node.js 22 or higher
- PostgreSQL database (local or cloud)
- AI provider API keys (OpenAI, Anthropic, or Google)

### Installation

```bash
# Clone repository
git clone https://github.com/UniversalStandards/PROJECT-SWARM.git
cd PROJECT-SWARM

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env
# Edit .env with your configuration

# Setup database
npm run db:push

# Start development server
npm run dev
```

Visit `http://localhost:5000` to access the workflow builder.

### First Workflow

1. **Create a new workflow** - Click "New Workflow" button
2. **Add agents** - Drag agent nodes from the sidebar
3. **Configure agents** - Set AI provider, model, and prompts
4. **Connect agents** - Draw connections to define workflow flow
5. **Execute** - Click "Run Workflow" and monitor execution

---

## 📚 Documentation Structure

This wiki is organized into the following sections:

### 1. Getting Started
- Installation and setup
- Quick start tutorials
- Basic concepts and terminology
- Your first workflow

### 2. User Guide
- Workflow builder interface
- Creating and editing workflows
- Agent configuration
- Execution and monitoring
- Cost management

### 3. Advanced Topics
- Scheduling and automation
- Version control
- Import/export workflows
- Analytics and reporting
- Keyboard shortcuts and productivity

### 4. Deployment
- Multi-platform deployment guide
- Cloudflare Pages + Workers
- GitHub Pages
- Self-hosted (Windows/Linux)
- Environment configuration

### 5. API Reference
- REST API endpoints
- Webhook API
- Authentication
- Error handling
- Rate limits

### 6. Developer Guide
- Architecture overview
- Database schema
- Contributing guidelines
- Custom integrations
- Testing

### 7. Reference
- Keyboard shortcuts
- Configuration options
- Troubleshooting
- FAQ
- Changelog

---

## 🤝 Contributing

We welcome contributions to PROJECT-SWARM! Here's how you can help:

- 🐛 **Report bugs** - Open an issue with detailed reproduction steps
- 💡 **Suggest features** - Share your ideas in the discussions
- 📝 **Improve documentation** - Help us make the docs better
- 🔧 **Submit pull requests** - Fix bugs or implement features

See **[Contributing Guide](./Contributing)** for detailed guidelines.

---

## 📞 Support & Community

### Get Help
- 📖 **Documentation** - Search this wiki
- 💬 **Discussions** - Ask questions in GitHub Discussions
- 🐛 **Issues** - Report bugs on GitHub Issues
- 📧 **Email** - Contact the maintainers

### Stay Updated
- ⭐ **Star the repo** - Get notifications for releases
- 👀 **Watch releases** - Stay informed about updates
- 🐦 **Follow updates** - Check the changelog regularly

---

## 📄 License

PROJECT-SWARM is open-source software. See the [LICENSE](https://github.com/UniversalStandards/PROJECT-SWARM/blob/main/LICENSE) file for details.

---

## 🎯 Next Steps

Ready to dive in? Here are some recommended next steps:

1. **[Install PROJECT-SWARM](./Installation)** - Set up your development environment
2. **[Create Your First Workflow](./First-Workflow)** - Build a simple workflow
3. **[Explore Features](./Features-Roadmap)** - Learn about all available features
4. **[Deploy to Production](./Multi-Platform-Deployment)** - Deploy your instance
5. **[Join the Community](./Community)** - Connect with other users

---

**Welcome to PROJECT-SWARM! Let's build amazing AI workflows together.** 🚀