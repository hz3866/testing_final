# testing_final

A Django project.

## Tech Stack

- Python: 3.11
- Django: 5.0

## Quick Start

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env

# Run migrations
python manage.py migrate

# Create superuser (optional)
python manage.py createsuperuser

# Run development server
python manage.py runserver
```

## Docker

```bash
# Build image
docker build -t testing_final:latest .

# Run container
docker run -p 8000:8000 testing_final:latest
```

## CI/CD

This project includes a GitHub Action workflow for automatic Docker image builds:
- Triggers on push to main/master branch
- Can be manually triggered via workflow_dispatch
- Pushes images to DockerHub
- Runs Trivy security scan

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `DOCKERHUB_USERNAME` | Your DockerHub username |
| `DOCKERHUB_TOKEN` | Your DockerHub access token |
