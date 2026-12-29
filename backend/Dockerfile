FROM python:3.12.16-slim AS builder

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12.16-slim

WORKDIR /app

COPY --from=builder /install /usr/local

RUN useradd --system --uid 10001 appuser \
    && mkdir -p /var/log/app \
    && chown appuser /var/log/app

COPY . .

USER appuser

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "wsgi:app"]
