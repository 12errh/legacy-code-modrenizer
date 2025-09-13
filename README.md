# Legacy Code Modernizer

An AI-powered SaaS platform that transforms legacy codebases into modern, maintainable applications.

## 🚀 Features

- **Multi-Language Support**: Convert from COBOL, Java, PHP, ASP.NET to Node.js, Python, Go, Rust
- **AI-Powered Analysis**: Intelligent code scanning and modernization recommendations
- **Human-in-the-Loop**: Side-by-side diff viewer with approval workflow
- **Enterprise Ready**: SOC 2 compliance, audit logs, team workspaces
- **GitHub Integration**: Direct import and export via GitHub/GitLab APIs
- **Real-time Collaboration**: Team-based code review and approval process

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │   AI Services   │
│   (Next.js)     │◄──►│   (NestJS)      │◄──►│   (Multi-Model) │
│                 │    │                 │    │                 │
│ • React + TS    │    │ • PostgreSQL    │    │ • GPT-5         │
│ • Tailwind CSS  │    │ • Redis Queue   │    │ • Claude 4      │
│ • shadcn/ui     │    │ • File Storage  │    │ • Gemini 2.5    │
│ • Monaco Editor │    │ • Auth & RBAC   │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🛠️ Tech Stack

### Frontend
- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS + shadcn/ui components
- **Code Editor**: Monaco Editor for diff viewing
- **Animations**: Framer Motion + GSAP
- **State Management**: Zustand + React Query

### Backend
- **Framework**: NestJS with TypeScript
- **Database**: PostgreSQL + Prisma ORM
- **Cache**: Redis for sessions and job queues
- **Queue**: BullMQ for background processing
- **Storage**: AWS S3 compatible storage
- **Auth**: JWT + OAuth (GitHub/GitLab)

### AI & ML
- **Primary**: GPT-5 for code conversion
- **Analysis**: Claude 4 Sonnet for repo analysis
- **Documentation**: Gemini 2.5 for content generation
- **Hosting**: Together.ai / Fireworks (MVP), self-hosted (scale)

### Infrastructure
- **Containerization**: Docker + Docker Compose
- **Orchestration**: Kubernetes (production)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana + Sentry
- **Security**: HashiCorp Vault for secrets

## 🚦 Getting Started

### Prerequisites
- Node.js 18+ and npm 8+
- Docker and Docker Compose
- PostgreSQL 14+
- Redis 6+

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd legacy-code-modernizer
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start development servers**
   ```bash
   npm run dev
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:3001
   - API Documentation: http://localhost:3001/api/docs

## 📁 Project Structure

```
legacy-code-modernizer/
├── frontend/                 # Next.js frontend application
│   ├── src/
│   │   ├── app/             # App router pages
│   │   ├── components/      # Reusable UI components
│   │   ├── lib/             # Utilities and configurations
│   │   └── types/           # TypeScript type definitions
│   ├── public/              # Static assets
│   └── package.json
├── backend/                  # NestJS backend application
│   ├── src/
│   │   ├── modules/         # Feature modules
│   │   ├── common/          # Shared utilities
│   │   ├── database/        # Database configuration
│   │   └── main.ts          # Application entry point
│   ├── prisma/              # Database schema and migrations
│   └── package.json
├── docker/                   # Docker configurations
├── docs/                     # Documentation
├── scripts/                  # Build and deployment scripts
└── package.json             # Root package.json (workspace)
```

## 🔧 Development

### Available Scripts

- `npm run dev` - Start both frontend and backend in development mode
- `npm run build` - Build both applications for production
- `npm run test` - Run all tests
- `npm run lint` - Lint all code
- `npm run docker:up` - Start services with Docker Compose
- `npm run docker:down` - Stop Docker services

### Environment Variables

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/legacy_modernizer"
REDIS_URL="redis://localhost:6379"

# AI Services
OPENAI_API_KEY="your-openai-key"
ANTHROPIC_API_KEY="your-anthropic-key"
GOOGLE_API_KEY="your-google-key"

# Authentication
JWT_SECRET="your-jwt-secret"
GITHUB_CLIENT_ID="your-github-client-id"
GITHUB_CLIENT_SECRET="your-github-client-secret"

# Storage
AWS_ACCESS_KEY_ID="your-aws-key"
AWS_SECRET_ACCESS_KEY="your-aws-secret"
AWS_S3_BUCKET="your-s3-bucket"
AWS_REGION="us-east-1"

# Application
FRONTEND_URL="http://localhost:3000"
BACKEND_URL="http://localhost:3001"
NODE_ENV="development"
```

## 🧪 Testing

### Running Tests
```bash
# Run all tests
npm run test

# Run frontend tests only
npm run test:frontend

# Run backend tests only
npm run test:backend

# Run tests in watch mode
npm run test:watch
```

### Test Coverage
```bash
npm run test:coverage
```

## 🚀 Deployment

### Docker Deployment
```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Production Deployment
```bash
# Build for production
npm run build

# Start production servers
npm run start
```

## 📊 Monitoring & Observability

- **Health Checks**: `/health` endpoint for service monitoring
- **Metrics**: Prometheus metrics at `/metrics`
- **Logging**: Structured JSON logging with correlation IDs
- **Error Tracking**: Sentry integration for error monitoring
- **Performance**: APM with request tracing

## 🔒 Security

- **Authentication**: JWT tokens with refresh mechanism
- **Authorization**: Role-based access control (RBAC)
- **Data Encryption**: At-rest and in-transit encryption
- **Input Validation**: Comprehensive request validation
- **Rate Limiting**: API rate limiting and DDoS protection
- **Audit Logging**: Complete audit trail for compliance

## 📈 Scaling

- **Horizontal Scaling**: Stateless application design
- **Database Scaling**: Read replicas and connection pooling
- **Caching**: Multi-level caching strategy
- **Queue Processing**: Distributed job processing
- **CDN**: Static asset delivery optimization

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [docs/](./docs/)
- **Issues**: [GitHub Issues](https://github.com/your-org/legacy-code-modernizer/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/legacy-code-modernizer/discussions)
- **Email**: support@legacymodernizer.com

## 🗺️ Roadmap

- [x] MVP Development
- [ ] Enterprise Features
- [ ] Multi-Language Support
- [ ] On-Premise Deployment
- [ ] Advanced AI Models
- [ ] Plugin Architecture

---

**Transform Legacy Code → Modern Future** 🚀
