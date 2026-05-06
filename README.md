# Snip
A URL shortener service. Shortens long URLs to compact, shareable links; redirects on access; tracks click counts.

# Features
- REST API for creating, retrieving, and resolving short links
- Custom slug support with collision detection
- Click counting on redirect
- PostgreSQL persistence with indexed slug lookups
- Containerized with Docker, deployed to Google Cloud Run

# Tech Stack
- Python 3.11, Flask
- SQLAlchemy + Alembic
- PostgreSQL (Cloud SQL)
- Gunicorn + Docker
- Google Cloud Run
