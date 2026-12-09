FROM python:3.11-slim

# Устанавливаем системные зависимости для psycopg2, Pillow и других пакетов
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    libjpeg-dev \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Открываем порт, который будет слушать Daphne
EXPOSE 8000

# Применяем миграции к базе данных, а затем запускаем Daphne
CMD python manage.py migrate --noinput && daphne -b 0.0.0.0 -p 8000 messenger.asgi:application