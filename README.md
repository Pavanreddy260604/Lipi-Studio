# Lipi-Studio 📝

A full-stack script editor application with AI-powered features, built with TypeScript, React, Express, and MongoDB.

## Overview

Lipi-Studio is a comprehensive script editing and management platform that combines a modern frontend interface with a powerful backend infrastructure. It includes authentication, AI-enhanced features, document processing, and real-time collaboration capabilities.

## Tech Stack

### Frontend (96.8% TypeScript)
- **Framework**: React 19 with Vite
- **Styling**: Tailwind CSS v4
- **State Management**: Zustand
- **Data Fetching**: TanStack React Query
- **Editor**: Monaco Editor
- **UI Components**: Lucide React icons, Framer Motion
- **Form Handling**: React Hook Form with Zod validation
- **Drag & Drop**: dnd-kit
- **Visualization**: Recharts
- **Markdown**: React Markdown with GitHub Flavored Markdown support

### Backend
- **Runtime**: Node.js with Express
- **Language**: TypeScript
- **Database**: MongoDB with Mongoose ODM
- **Cache**: Redis (ioredis)
- **AI Integration**: 
  - Google Generative AI
  - LlamaIndex (with Ollama support)
  - Qdrant vector database
- **Document Processing**: PDF parsing, Word document support (Mammoth)
- **Security**: 
  - JWT authentication
  - bcryptjs password hashing
  - Helmet for HTTP headers
  - XSS protection
  - MongoDB sanitization
  - Rate limiting
- **File Upload**: Multer
- **Email**: Nodemailer
- **Monitoring**: Prometheus client
- **Compression**: GZIP support

## Project Structure

```
Lipi-Studio/
├── frontend/              # React + Vite frontend application
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
├── backend/               # Express.js backend API
│   ├── src/
│   │   ├── index.ts       # Main server entry
│   │   └── tests/         # Test suite
│   ├── package.json
│   └── tsconfig.json
├── docker-compose.yml     # Database services configuration
├── package.json           # Root workspace configuration
└── README.md             # This file
```

## Getting Started

### Prerequisites
- Node.js (v18+)
- npm or yarn
- Docker & Docker Compose (for database services)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Pavanreddy260604/Lipi-Studio.git
cd Lipi-Studio
```

2. **Install dependencies**
```bash
npm install
```

3. **Start database services**
```bash
npm run db:up
```

### Development

Start both frontend and backend development servers concurrently:

```bash
npm run dev
```

Or run them separately:

```bash
# Frontend only
npm run frontend

# Backend only
npm run backend
```

### Building

Build the project for production:

```bash
npm run build
```

### Testing

Run backend tests:

```bash
npm run test          # Standard test suite
npm run test:brutal   # Extended test suite
```

Run frontend tests:

```bash
cd frontend && npm run test
```

## Features

### Core Capabilities
- 📝 **Advanced Script Editing** - Full-featured editor with syntax highlighting
- 🤖 **AI Integration** - Powered by Google Generative AI and LlamaIndex
- 📄 **Document Processing** - Support for PDF, Word, and text documents
- 🔐 **Secure Authentication** - JWT-based user authentication with bcryptjs
- 💾 **Database Storage** - MongoDB for persistent data
- ⚡ **Caching** - Redis for performance optimization
- 📊 **Monitoring** - Prometheus metrics integration
- 🎨 **Modern UI** - Responsive design with Tailwind CSS and animations
- 🔄 **Drag & Drop** - Intuitive interface with dnd-kit
- 📱 **Mobile Friendly** - Responsive layout for all devices

## API Integration

The backend provides RESTful API endpoints for:
- User authentication and authorization
- Script management and CRUD operations
- AI-powered text processing and analysis
- Document upload and processing
- User profile management

## Security Features

- JWT token-based authentication
- Password hashing with bcryptjs
- MongoDB injection protection
- XSS attack prevention
- HTTP header security with Helmet
- Rate limiting to prevent abuse
- CORS configuration for cross-origin requests
- Input validation with Zod

## Database Setup

The project uses Docker Compose to manage database services. Configuration is in `docker-compose.yml`.

Start services:
```bash
npm run db:up
```

Stop services:
```bash
npm run db:down
```

## Scripts

### Root Level
- `npm run dev` - Start frontend and backend concurrently
- `npm run backend` - Start backend dev server
- `npm run frontend` - Start frontend dev server
- `npm run db:up` - Start Docker database services
- `npm run db:down` - Stop Docker database services

### Backend
- `npm run dev` - Development mode with auto-reload
- `npm run build` - Compile TypeScript to JavaScript
- `npm run start` - Run compiled backend
- `npm run test` - Run test suite
- `npm run test:brutal` - Run extended tests

### Frontend
- `npm run dev` - Development server with Vite
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run test` - Run frontend tests

## Environment Variables

Create `.env` files in the backend and frontend directories with necessary configuration:

**Backend `.env`** (example):
```
DATABASE_URL=mongodb://localhost:27017/lipi-studio
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret
GOOGLE_AI_API_KEY=your_google_api_key
```

**Frontend `.env`** (example):
```
VITE_API_URL=http://localhost:3000
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or suggestions, please open an issue on the [GitHub repository](https://github.com/Pavanreddy260604/Lipi-Studio).

## Languages & Composition

- **TypeScript**: 96.8%
- **CSS**: 2.7%
- **Other**: 0.5%

---

**Made with ❤️ by Pavanreddy260604**
