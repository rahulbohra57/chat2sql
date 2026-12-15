# Chat2SQL

**Ask a database a question in plain English and get the answer as a table, a chart and the SQL behind it.**

**[Try the live app](https://chat2sql-frontend.onrender.com)** (user `admin`, password `admin@123`, sample data only). It runs on free hosting, so the first load can take up to a minute.

## Why I built it

People who need answers from a database often can't write SQL, so they wait for someone who can. Chat2SQL lets them ask directly, and shows the query so an analyst can check it.

For example:

- *Which product has the highest rating?*
- *Show average salary by job title*
- *Which course has the most students enrolled?*

## How it works

```mermaid
flowchart LR
    Q[Question] --> API[FastAPI]
    DB[(PostgreSQL)] -- table and column names --> API
    API --> G[Gemini writes SQL]
    G --> C{Read-only?}
    C -- no --> X[Blocked]
    C -- yes --> R[Run query]
    R --> O[Table, chart and SQL]
```

1. The backend reads the database structure, so new tables work without any setup.
2. Gemini gets that structure with the question and writes a PostgreSQL query.
3. A check blocks any query containing words such as `DELETE`, `UPDATE` or `DROP`.
4. The query runs with a 30-second limit and returns at most 500 rows.
5. Results with a label and a number are also drawn as a bar chart.

## Tech stack

| Part | Tools |
|---|---|
| Frontend | Next.js, TypeScript, Recharts |
| Backend | Python, FastAPI, SQLAlchemy |
| AI | Google Gemini 2.5 Flash |
| Database | PostgreSQL on Supabase, with sample HR, shop and school data |
| Hosting | Render |

## Run it locally

You need Python 3.11, Node.js, a PostgreSQL database and a Gemini API key. `seed.sql` deletes and recreates its sample schemas, so load it into an empty database.

```bash
git clone https://github.com/rahulbohra57/chat2sql.git
cd chat2sql
psql "$DATABASE_URL" -f seed.sql

# Backend
cp .env.example backend/.env    # then add your own values
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload

# Frontend, in a second terminal
cd frontend
npm install
npm run dev
```

Then open http://localhost:3000.

## Next steps

- Connect through a read-only database user, as a second layer of protection behind the keyword check
- Move sign-in to the backend
- Measure accuracy on a fixed set of test questions
