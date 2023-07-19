## Поднятие docker container
1. Переходим в папку backend:
```sh
cd backend
```
2. Прописываем:
```sh
docker compose up --build
```
(при этом в папке должен находиться .env файл со всеми переменными окружения)
## Создаем виртуальное окружение
3. Создаем virtual environment: 
```sh
python3 -m venv ./venv
```
4. Активируем venv:
```sh
. ./venv/bin/activate
```
## Устанавливаем зависимости
5. Устанавливаем все зависимости:
```sh
pip install -r requirements.txt
```
## Делаем миграции и запускаем сервер
6. Переходим в папку проекта: 
```bash
cd sirius
```
7. Делаем миграции в базу:
```bash
python manage.py migrate
```
Если миграции не работают, по какой-то причине, можно воспользоваться следующей командой для полного ресета базы:
```bash
python manage.py reset_db -c
```
8. Запускаем сервер:
```bash
python manage.py runserver
```

---

## Данные учёток

|               | Администратор  | Руководитель | Специалист СБ | Сотрудник охраны |
|:------------- |:--------------:| ------------:| -------------:| ----------------:|
| username      | `user3`        | `unique`     | `creator`     | `deletor`        |
| password      | `user3`        | `unique`     | `creator`     | `deletor`        |
