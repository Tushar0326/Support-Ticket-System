Support Ticket System
🚀 Overview

A full-stack Support Ticket System that enables users to submit and manage support requests with LLM-powered auto-classification.
When a user enters a ticket description, the system intelligently suggests the most relevant category and priority, while still allowing manual override.

The application is fully containerized and can be started with a single Docker command.

🧱 Tech Stack

Backend

Django 5 + Django REST Framework

PostgreSQL

Gunicorn

Frontend

React (Vite)

Axios

AI Integration

OpenAI GPT-4o-mini (fast, cost-efficient classification)

Infrastructure

Docker & Docker Compose

✨ Key Features
🎫 Ticket Management

Create support tickets

Update ticket status

View newest tickets first

Instant optimistic UI updates

🤖 LLM Auto-Classification

Automatic category suggestion

Automatic priority suggestion

User can override AI recommendations

Debounced API calls to reduce cost

Graceful fallback if LLM is unavailable

🔍 Advanced Filtering & Search

Supports combined filters:

?category=

?priority=

?status=

?search= (title + description)

📊 Analytics Dashboard

Total tickets

Open tickets

Average tickets per day

Priority breakdown

Category breakdown

✅ Implemented using database-level aggregation (annotate/aggregate) for performance.

🐳 Quick Start (Recommended)
1️⃣ Add environment variables

Create a .env file in the project root:

OPENAI_API_KEY=your_openai_api_key_here
2️⃣ Run the application
docker-compose up --build
🌐 Access the Application

Frontend: http://localhost:5173

Backend API: http://localhost:8000

Admin Panel: http://localhost:8000/admin

🧪 Example API Endpoints
GET    /api/tickets/
POST   /api/tickets/
PATCH  /api/tickets/<id>/
GET    /api/tickets/stats/
POST   /api/tickets/classify/
🧠 Design Decisions
✅ Database-Level Aggregation

Used Django ORM annotate and aggregate for the stats endpoint to ensure scalability and avoid Python-level loops.

✅ Debounced LLM Calls

Implemented a 600ms debounce on description input to:

reduce unnecessary API calls

improve performance

lower LLM cost

✅ Optimistic UI Updates

New tickets appear instantly in the UI before server confirmation to improve perceived performance.

✅ Graceful LLM Failure Handling

If the OpenAI service is unavailable:

ticket creation still works

system returns safe defaults

user experience remains intact

✅ Environment-Based Configuration

Sensitive keys are injected via environment variables and never hardcoded.

📦 Project Structure
Support Ticket System/
├── backend/
├── frontend/
├── docker-compose.yml
├── .env.example
└── README.md
🔮 Future Improvements

Authentication & user roles

Pagination for ticket list

Caching for stats endpoint

Streaming LLM responses

Production deployment (NGINX)

👤 Author
Tushar Raj Choudhary

✅ Submission Notes

Fully containerized

One-command startup

No hardcoded secrets

Graceful error handling implemented

LLM integration production-aware

⭐ Thank you for reviewing this project!