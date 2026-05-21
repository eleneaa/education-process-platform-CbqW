FROM python:3.10

WORKDIR /app

RUN apt-get update && apt-get install -y postgresql-client

COPY backend/pyproject.toml backend/
WORKDIR /app/backend
RUN pip install -q -e . 2>&1 | grep -v "Running setup.py"

COPY backend/app app/
COPY backend/alembic.ini .

CMD python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
