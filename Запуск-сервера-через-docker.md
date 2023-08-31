1. Клонируем git репозиторий:

`git clone https://github.com/siriuscollegedevs/bft.git`

2. Переходим в папку bft:

`cd bft`

3. Находясь в папке bft прописываем:

`docker compose up --build`

4. Ждем поднятия сервера и, когда джанго пропишет следующие строки:

`django_bft    | Starting development server at http://0.0.0.0:8000/`

`django_bft    | Quit the server with CONTROL-C.`

Переходим на url: `http://localhost:49558/`


Дефолтный аккаунт администратора:

Логин: `admin`

Пароль: `admin`