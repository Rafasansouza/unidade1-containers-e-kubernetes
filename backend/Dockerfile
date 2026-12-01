ARG PYTHON_TAG=3.12-slim
FROM python:${PYTHON_TAG}

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# requirements-prod.txt = requirements.txt original + gunicorn
COPY requirements.txt requirements-prod.txt ./
RUN pip install --no-cache-dir -r requirements-prod.txt

COPY . .

RUN useradd --create-home --shell /usr/sbin/nologin appuser \
    && chown -R appuser:appuser /app
USER appuser

EXPOSE 5000

# Workers sync (processos) e não threads: o PostgresRepository guarda uma única
# conexão psycopg2 em self.conn, que não deve ser compartilhada entre threads.
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--access-logfile", "-", "run:app"]
