# ==========================================
# MUTUAL FUND DASHBOARD — DOCKER IMAGE
# ==========================================
# One image, two jobs:
#   - default: serve the dashboard on port 8000 (run_dashboard.py)
#   - override the command to run the ETL pipeline (run_pipeline.py)
#
# This file lives in docker/ so hosting platforms that auto-detect a root
# Dockerfile (such as Vercel) keep deploying the static site. The build
# context is still the project root. Run these from the project root:
#
# Build:  docker build -f docker/Dockerfile -t mutual-fund-dashboard .
# Serve:  docker run --rm -p 8000:8000 mutual-fund-dashboard
# ETL:    docker run --rm mutual-fund-dashboard python run_pipeline.py
#
# Files kept out of the image are listed in docker/Dockerfile.dockerignore
# (Docker reads it automatically when it builds this Dockerfile).

# Same Python minor version as the daily GitHub Actions sync
FROM python:3.13-slim

# No .pyc files, unbuffered logs (so `docker logs` shows output live),
# and UTF-8 for the pipeline's child processes
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONIOENCODING=utf-8 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

# Install dependencies first so this layer is cached
# until requirements.txt changes
COPY requirements.txt .
RUN pip install -r requirements.txt

# Application code and the committed dashboard data
COPY . .

# Folders the pipeline writes to
RUN mkdir -p data/raw data/cleaned data/output logs

EXPOSE 8000

# Healthy once the dashboard answers on port 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/', timeout=4)" || exit 1

# run_dashboard.py shuts down cleanly on KeyboardInterrupt,
# so `docker stop` sends SIGINT instead of SIGTERM
STOPSIGNAL SIGINT

CMD ["python", "run_dashboard.py"]
