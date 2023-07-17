## Поднятие docker container
1. Переходим в папку backend: `cd backend`
2. Прописываем: `docker compose up --build` (при этом в папке должен находиться .env файл со всеми переменными окружения)
## Создаем виртуальное окружение
3. Создаем virtual environment: `python3 -m venv ./venv`
4. Активируем venv: `. ./venv/bin/activate`
## Устанавливаем зависимости
5. Устанавливаем все зависимости: `pip install -r requirements.txt`
## Делаем миграции и запускаем сервер
6. Переходим в папку проекта: `cd sirius`
7. Делаем миграции в базу: `python manage.py migrate`
8. Запускаем сервер: `python manage.py runserver`