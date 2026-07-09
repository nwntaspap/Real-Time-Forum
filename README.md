# 🚀 Real-Time Forum

A modern, full-stack forum application with real-time chat capabilities built with **Clean Architecture** principles.

---

## ✨ Features

### Core Forum Functionality
- **User Authentication** — Secure registration and login with password hashing
- **Create & Browse Posts** — Share ideas and discussions with the community
- **Comments & Interactions** — Engage with posts through comments and reactions
- **Category Organization** — Posts organized by topics and categories
- **Search & Filtering** — Easily find posts by keywords and categories

### Real-Time Chat
- **One-to-One Messaging** — Real-time direct messaging between users
- **WebSocket Support** — Instant message delivery and online presence
- **Chat History** — Full message history with pagination
- **Unread Indicators** — Track unread messages with counters
- **Online Status** — See which users are currently online
- **Mark as Read** — Track read/unread state for conversations

---

## 🛠️ Tech Stack

### Backend
- **Language:** Go 1.24.4
- **Database:** SQLite 3
- **Real-Time:** WebSocket (gorilla/websocket)
- **Security:** bcrypt password hashing, bcryptx crypto package
- **Architecture:** Clean Architecture with Dependency Inversion

### Frontend
- **HTML/CSS/JavaScript** — Vanilla web stack
- **WebSocket Client** — For real-time chat communication

### DevOps & Tools
- **Docker** — Containerization support
- **Docker Compose** — Multi-container orchestration
- **Linting:** ESLint with Prettier
- **Build System:** Makefile for efficient builds

---

## 🏗️ Architecture

The application follows **Clean Architecture** principles with three distinct layers:

### Domain Layer
- Core business entities and models
- No external dependencies
- Pure business rules

### Application Layer
- Use case implementations
- Business logic orchestration
- No infrastructure concerns

### Infrastructure Layer
- HTTP handlers and routing
- Database repositories
- WebSocket management
- Server configuration

### Key Design Principles
✓ **Separation of Concerns** — Each component has a single responsibility  
✓ **Dependency Inversion** — Higher layers depend on abstractions  
✓ **Testability** — Loose coupling enables comprehensive testing  
✓ **Maintainability** — Clear structure improves long-term maintenance

---

## 🚀 Quick Start

### Prerequisites
- Go 1.24.4 or higher
- Docker & Docker Compose (optional)
- Node.js (for frontend tools)

### Local Setup

```bash
# Clone the repository
git clone https://platform.zone01.gr/git/geoikonomou/real-time-forum.git
cd real-time-forum

# Install dependencies
go mod download

# Build the project
make build

# Run the server
./cmd/server/main
```

### Docker Setup

```bash
# Start with Docker Compose
docker-compose up -d

# Access the application
open http://localhost:8080
```

---

## 📁 Project Structure

```
.
├── cmd/                          # Command-line entry points
│   └── server/                   # Server application
├── internal/                      # Private application code
│   ├── domain/                   # Domain layer (business logic)
│   ├── app/                      # Application layer (use cases)
│   ├── infra/                    # Infrastructure layer (adapters)
│   ├── bootstrap/                # Application initialization
│   ├── config/                   # Configuration management
│   └── pkg/                      # Internal utilities
├── frontend/                      # Frontend static files
├── db/                           # Database migrations & schemas
├── docker-compose.yml            # Docker Compose configuration
└── Makefile                      # Build and development tasks
```

---

## 🔌 API Endpoints

### Authentication
- `POST /api/v1/auth/register` — Register new user
- `POST /api/v1/auth/login` — Login with credentials

### Posts
- `GET /api/v1/posts` — List all posts with filters
- `POST /api/v1/posts` — Create new post
- `GET /api/v1/posts/:id` — Get post details
- `POST /api/v1/posts/:id/comments` — Add comment

### Chat
- `POST /api/v1/chat/init` — Initialize or retrieve conversation
- `GET /api/v1/chat/users` — Get chat user list with online status
- `WebSocket /ws/chat` — Real-time messaging connection

---

## 💬 Development

### Code Quality
```bash
# Lint JavaScript/TypeScript
npm run lint

# Fix linting issues
npm run lint:fix

# Format code
npm run format

# Check formatting
npm run format:check
```

### Build
```bash
# Build the project
make build

# Run with hot-reload
make dev
```

---

## 📚 Documentation

- **[Architecture Details](./README_ARCHITECTURE.md)** — Deep dive into the Clean Architecture implementation
- **[Chat Feature Specification](./CHAT_FEATURE.md)** — Complete WebSocket protocol and chat implementation
- **[API Reference](./backend_api_reference.md)** — Detailed API documentation
- **[Docker Setup](./DOCKER_SETUP.md)** — Container configuration guide

---

## 📄 License

ISC License — See [LICENSE](./LICENSE) file for details

---

## 👨‍💻 Contributing

We welcome contributions! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

**Built with ❤️ using Clean Architecture principles**
