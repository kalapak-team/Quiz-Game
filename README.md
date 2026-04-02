<div align="center">

# 🎯 Quiz Arena

### An AI-Powered Full-Stack Quiz Platform

[![PHP](https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A modern, bilingual quiz platform with an AI-powered question generator (RAG pipeline via Google Gemini), timed challenge mode, topic-based browsing, and a full admin management panel.

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API Docs](#-api-reference) • [Docker](#-docker-deployment)

</div>

---

## Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Environment Variables](#environment-variables)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Docker Deployment](#-docker-deployment)
- [API Reference](#-api-reference)
- [AI Quiz Generation](#-ai-quiz-generation)
- [Admin Panel](#-admin-panel)
- [Testing](#-testing)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

| Category | Details |
|---|---|
| 🕐 **Timed Quiz** | Countdown timer per question with instant answer feedback |
| 📚 **Topic-Based** | Browse, filter, and search topics and categories |
| 📊 **Smart Scoring** | Track score, streak, and accuracy throughout each session |
| 🤖 **AI Quiz Generator** | Upload a PDF → auto-generate questions via Google Gemini RAG pipeline |
| 🔐 **Admin Panel** | Full CRUD for categories, topics, and questions |
| 🔑 **Google OAuth** | One-click admin login via Google |
| 🌐 **Multilingual** | English 🇺🇸 and Khmer 🇰🇭 UI with one-click toggle |
| 🌙 **Dark / Light Mode** | System-aware theme with manual override |
| 🐳 **Docker Ready** | Production multi-stage Dockerfiles for both services |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Laravel 13, PHP 8.3+, Laravel Sanctum, Laravel Fortify |
| **Frontend** | React 19, Vite 8, React Router DOM 7 |
| **AI / LLM** | Google Gemini API (`gemini-2.0-flash`, `text-embedding-004`) |
| **PDF Parsing** | `smalot/pdfparser` |
| **Authentication** | Laravel Sanctum (API tokens), Laravel Socialite (Google OAuth) |
| **Database** | PostgreSQL |
| **Testing** | Pest 4 |
| **Containerization** | Docker (multi-stage builds) |

---

## 🏗 Architecture

```
quiz_game/
├── backend/                        # Laravel REST API
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/        # API controllers (Admin, Quiz, PDF, Auth)
│   │   │   ├── Middleware/         # admin.token guard
│   │   │   └── Requests/          # Form request validation
│   │   ├── Models/                 # User, Admin, Question, Topic, Category, DocumentChunk
│   │   └── Services/
│   │       └── GeminiQuizGeneratorService.php  # RAG pipeline logic
│   ├── routes/
│   │   ├── api.php                 # All REST endpoints
│   │   └── web.php
│   ├── database/migrations/
│   └── Dockerfile                  # Multi-stage: Composer → Node build → PHP runtime
│
└── frontend/                       # React SPA
    ├── src/
    │   └── App.jsx                 # All views (Home, Quiz, About, Admin)
    └── Dockerfile                  # Multi-stage: Node build → serve
```

---

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed on your machine:

- [PHP 8.3+](https://www.php.net/downloads)
- [Composer 2](https://getcomposer.org/)
- [Node.js 20+](https://nodejs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- A [Google Gemini API key](https://ai.google.dev/)
- *(Optional)* [Docker](https://www.docker.com/) for containerized deployment

### Environment Variables

Inside `backend/`, copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Then fill in the required values:

```env
APP_NAME="Quiz Arena"
APP_KEY=                            # auto-generated (see setup steps)
APP_URL=http://localhost:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=quiz_game
DB_USERNAME=postgres
DB_PASSWORD=your_password

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key
GEMINI_EMBEDDING_MODEL=text-embedding-004
GEMINI_GENERATION_MODEL=gemini-2.0-flash
GEMINI_CHUNK_SIZE=1200
GEMINI_CHUNK_OVERLAP=200

# Google OAuth (admin login)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/api/admin/google/callback

# Laravel Sanctum
SANCTUM_STATEFUL_DOMAINS=localhost:5173
```

### Backend Setup

```bash
cd backend

# 1. Install PHP dependencies
composer install

# 2. Generate application key
php artisan key:generate

# 3. Run database migrations
php artisan migrate

# 4. Build frontend assets
npm install && npm run build

# 5. Start the development server
php artisan serve
```

> **Tip:** Use the all-in-one dev command to start Laravel, Vite, queue worker, and log watcher concurrently:
>
> ```bash
> composer run dev
> ```

### Frontend Setup

```bash
cd frontend

npm install
npm run dev
```

The React SPA will be available at **http://localhost:5173**, proxying API requests to the Laravel backend at `http://localhost:8000`.

---

## 🐳 Docker Deployment

Each service ships with a production-grade multi-stage Dockerfile.

### Backend

```bash
cd backend

docker build -t quiz-arena-backend .

docker run -p 10000:10000 \
  -e APP_KEY="base64:your_app_key" \
  -e DB_HOST=your_db_host \
  -e DB_DATABASE=quiz_game \
  -e DB_USERNAME=postgres \
  -e DB_PASSWORD=your_password \
  -e GEMINI_API_KEY=your_gemini_key \
  -e RUN_MIGRATIONS=true \
  quiz-arena-backend
```

> Set `RUN_MIGRATIONS=true` only on the **first** deployment to avoid running migrations on every restart.

### Frontend

```bash
cd frontend

docker build -t quiz-arena-frontend .

docker run -p 4173:4173 quiz-arena-frontend
```

The frontend will be served at **http://localhost:4173**.

---

## 📡 API Reference

All endpoints are prefixed with `/api`.

### Public Endpoints

| Method | Endpoint | Description |
|:---:|---|---|
| `GET` | `/questions` | List all quiz questions |
| `GET` | `/categories` | List all categories |
| `GET` | `/topics` | List all topics |
| `POST` | `/pdf/extract` | Extract raw text from an uploaded PDF |
| `POST` | `/quiz-generator/index-document` | Chunk and embed a document for RAG |
| `POST` | `/quiz-generator/generate-questions` | Generate questions from an indexed document |
| `POST` | `/admin/login` | Admin login (email + password) |
| `GET` | `/admin/google/redirect` | Redirect to Google OAuth consent screen |
| `GET` | `/admin/google/callback` | Google OAuth callback handler |

### Protected Admin Endpoints

> Requires `Authorization: Bearer {token}` header (issued on login).

| Method | Endpoint | Description |
|:---:|---|---|
| `POST` | `/admin/logout` | Revoke admin session token |
| `GET` | `/admin/categories` | List all categories |
| `POST` | `/admin/categories` | Create a new category |
| `PUT` | `/admin/categories/{id}` | Update a category |
| `DELETE` | `/admin/categories/{id}` | Delete a category |
| `GET` | `/admin/questions` | List all questions |
| `POST` | `/admin/questions` | Create a new question |
| `PUT` | `/admin/questions/{id}` | Update a question |
| `DELETE` | `/admin/questions/{id}` | Delete a question |
| `GET` | `/admin/topics` | List all topics |
| `POST` | `/admin/topics` | Create a new topic |
| `PUT` | `/admin/topics/{id}` | Update a topic |
| `DELETE` | `/admin/topics/{id}` | Delete a topic |
| `POST` | `/admin/topics/upload-image` | Upload a topic cover image |

---

## 🤖 AI Quiz Generation

Quiz Arena uses a **Retrieval-Augmented Generation (RAG)** pipeline powered by Google Gemini to automatically create quiz questions from any PDF document.

```
PDF Upload → Text Extraction → Chunking → Vector Embedding → Cosine Similarity Retrieval → Gemini Generation
```

### How it works

1. **Extract** — `POST /api/pdf/extract`  
   The PDF is parsed with `smalot/pdfparser` to extract raw text.

2. **Index** — `POST /api/quiz-generator/index-document`  
   The text is split into overlapping chunks (default: 1 200 chars, 200 overlap) and each chunk is embedded with Gemini's `text-embedding-004` model. Embeddings are stored in the `document_chunks` table.

3. **Generate** — `POST /api/quiz-generator/generate-questions`  
   A query is embedded and compared to stored chunks via cosine similarity. The top-k most relevant chunks are sent to `gemini-2.0-flash` as context, which returns structured multiple-choice questions.

### Configuration

| Variable | Default | Description |
|---|---|---|
| `GEMINI_API_KEY` | — | Your Google AI Studio API key |
| `GEMINI_EMBEDDING_MODEL` | `text-embedding-004` | Embedding model |
| `GEMINI_GENERATION_MODEL` | `gemini-2.0-flash` | Generation model |
| `GEMINI_CHUNK_SIZE` | `1200` | Characters per chunk |
| `GEMINI_CHUNK_OVERLAP` | `200` | Overlap between consecutive chunks |

---

## 🔐 Admin Panel

Admins authenticate via **email/password** or **Google OAuth**. On success, a Sanctum bearer token is issued and stored client-side.

The admin panel provides full CRUD for:

- **Categories** — top-level groupings (e.g. Science, History)
- **Topics** — sub-groups with optional cover images
- **Questions** — multiple-choice items with a correct answer flag

---

## 🧪 Testing

Tests are written with [Pest](https://pestphp.com/) 4.

```bash
cd backend

# Run all tests
php artisan test

# Or directly with Pest
./vendor/bin/pest

# Run with coverage
./vendor/bin/pest --coverage
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'feat: add your feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.

---

## 📄 License

This project is open-sourced under the [MIT License](LICENSE).

---

<div align="center">

Built with ❤️ by **Rom Chamraeun** · Phnom Penh, Cambodia 🇰🇭

</div>
