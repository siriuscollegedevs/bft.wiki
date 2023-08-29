Находясь в папке bft прописываем:

`docker compose up --build`

Ждем поднятия сервера и, когда джанго пропишет следующие строки:

`django_bft    | Performing system checks...
django_bft    | 
django_bft    | System check identified no issues (0 silenced).
django_bft    | August 29, 2023 - 20:22:54
django_bft    | Django version 4.2.2, using settings 'sirius.settings'
django_bft    | Starting development server at http://0.0.0.0:8000/
django_bft    | Quit the server with CONTROL-C.`

Переходим на url: `http://localhost:49558/`