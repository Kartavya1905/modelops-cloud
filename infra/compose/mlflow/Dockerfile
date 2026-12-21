# MLflow tracking server + model registry, with the drivers the upstream image lacks:
#   psycopg2 -> PostgreSQL backend store
#   boto3    -> S3-compatible artifact store (SeaweedFS)
FROM python:3.15.2-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt /tmp/requirements.txt
RUN pip install -r /tmp/requirements.txt && rm /tmp/requirements.txt

COPY init_buckets.py /opt/modelops/init_buckets.py

# Run as an unprivileged user; the container filesystem is mounted read-only in Compose.
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin mlflow
USER 10001
WORKDIR /tmp

LABEL org.opencontainers.image.vendor=modelops \
      org.opencontainers.image.title=modelops-mlflow

EXPOSE 5000
