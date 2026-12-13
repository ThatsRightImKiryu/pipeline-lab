# ВНИМАНИЕ: базовый образ устарел специально — на занятии Trivy покажет,
# чем это грозит, и мы починим его вместе с преподавателем (занятие 1, шаг 4).
FROM python:3.12-slim

WORKDIR /app

RUN python -m pip install --no-cache-dir --upgrade "setuptools>=78.1.1"
RUN apt-get update && apt-get install -y --only-upgrade libc-bin libc6 libssl3t64 openssl openssl-provider-legacy libzstd1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
