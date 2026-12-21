# Book Review App

A web app for discovering and reviewing books. Users can sign up, search for any book through the Google Books API, add it to the catalogue with a cover image, and leave star ratings and comments. The home page loads trending bestsellers automatically, and each user has a profile page with their reviews.

Built as a cloud computing project on AWS: the database runs on **Amazon RDS (MySQL)** and book covers are stored in **Amazon S3**.

## Features

- Sign up and log in, with passwords hashed using bcrypt
- Book search powered by the Google Books API
- Add a book with its Google cover or upload your own image to S3
- Star ratings and written reviews for each book
- Profile page listing your reviews
- Trending bestsellers synced on startup, with their covers copied to S3
- API documented in OpenAPI format (`API_Documentation.yaml`)

## Tech stack

| Part | Built with |
| --- | --- |
| Backend | Python, Flask, Flask-SQLAlchemy, Flask-Bcrypt |
| Frontend | Jinja2 templates, HTML, CSS |
| Database | MySQL on Amazon RDS |
| File storage | Amazon S3 (via boto3) |
| External API | Google Books API |
| CI | GitHub Actions |

## Project structure

```
app.py                  Flask app: models, routes, S3 uploads, Google Books sync
create_tables.py        creates the database tables
templates/              pages (home, search, review, profile, login, register)
static/style.css        styling
API_Documentation.yaml  OpenAPI description of the endpoints
```

## Running it locally

```bash
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Set the environment variables listed in `.env.example` (database connection, Flask secret key, S3 bucket and region). AWS credentials are read the standard boto3 way, for example from `aws configure`.

```bash
python create_tables.py
python app.py
```

Then open http://localhost:8000.
