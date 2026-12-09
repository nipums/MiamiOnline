FROM python:3.11-slim

# Устанавливаем системные зависимости для psycopg2 и других пакетов
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Открываем порт, который будет слушать Daphne
EXPOSE 8000

# Команда для запуска Daphne (без SSL, чтобы работало в CI)
CMD ["daphne", "-b", "0.0.0.0", "-p", "8000", "messenger.asgi:application"]