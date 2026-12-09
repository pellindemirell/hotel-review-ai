# Hotel Review AI

**English** · [Türkçe](README.tr.md)

A platform that turns hotel guest reviews into work for the right team. It reads each review, finds what the guest talks about (room, food, staff, cleanliness and more), scores the sentiment of each part, and routes problems to the responsible department as action items.

Built by a team of interns during a summer 2026 software development internship.

## Features

- **Review import.** Add reviews one by one or in bulk from CSV and Excel files.
- **Aspect-based sentiment analysis.** Each review is split into clauses; every clause gets an aspect, a category and a sentiment.
- **Department routing.** Negative findings become action items for the department that owns them, with severity and urgency.
- **LLM analysis.** Deeper review analysis and a RAG-based chat assistant with an LLM (Google Gemini), when a key is set.
- **Dashboard.** Category and department statistics per hotel; several hotels in one installation.
- **Accounts and roles.** JWT sign-in with BCrypt-hashed passwords; staff and users per hotel and department.
- **Background analysis.** A worker processes the analysis queue so imports return quickly.

## Architecture

```text
Client ──HTTP──► HotelReviewAI.Api (ASP.NET Core, port 5012)
                   │  MediatR commands and queries (Application)
                   │  EF Core + PostgreSQL (Persistence)
                   └──HTTP──► ai-service (Python FastAPI, port 8000)
                                 ABSA, categories, department routing, LLM
                                 └──► PostgreSQL
```

| Part | Technology |
| --- | --- |
| API | C#, ASP.NET Core (.NET 10), Clean Architecture (`Api`, `Application`, `Domain`, `Infrastructure`, `Persistence`, `Shared`), MediatR (CQRS), FluentValidation, Mapster, Serilog, OpenAPI with Scalar |
| Data | Entity Framework Core migrations, PostgreSQL 16 (Npgsql) |
| AI service | Python, FastAPI, PyTorch, scikit-learn, spaCy, SQLAlchemy, Google Gemini |
| Tests | xUnit, FluentAssertions, NSubstitute (API); pytest (AI service); Postman collection |
| Run | Docker Compose: PostgreSQL, AI service and API |
| CI | GitHub Actions: restore and build the .NET solution |

## Run it

1. Create a `.env` file next to `docker-compose.yml` and set your own values:

   ```bash
   DB_PASSWORD=change-me
   JWT_SECRET=a-long-random-secret-of-at-least-32-characters
   ```

   Keep `.env` out of Git; `.gitignore` already excludes it. The compose file has development defaults; don't use them outside your machine.

2. Start everything:

   ```bash
   docker compose up --build
   ```

3. Open the API reference at <http://localhost:5012/scalar/v1> and the AI service at <http://localhost:8000/docs>.

Optional AI service settings: `GEMINI_API_KEY` turns on LLM analysis, and `AI_SERVICE_API_KEY` protects the AI service's write endpoints.

## Tests

```bash
dotnet test src/HotelReviewAI.Tests
```

```bash
cd ai-service
pip install -r requirements.txt -r requirements-dev.txt
pytest
```

## Data and privacy

Imported reviews can contain the names of the people who wrote them. Keep that data in your own database and out of Git.

## Team

Developed by a team of interns. Maintained by Pelin Demirel · [GitHub](https://github.com/pellindemirell)
