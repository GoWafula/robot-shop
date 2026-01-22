FROM python:3.9-slim

ENV INSTANA_SERVICE_NAME=payment \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY *.py .
COPY payment.ini .

EXPOSE 8080

RUN useradd -m appuser
USER appuser

CMD ["uwsgi", "--ini", "payment.ini"]
