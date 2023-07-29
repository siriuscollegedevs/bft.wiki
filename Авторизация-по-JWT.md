# Авторизация по токенам (login, refresh, logout)
## Login пользователя
* Отправляется **POST** запрос на **/auth/login**.
В теле запроса передаются креды пользователя:
```json
{
    "username": "username",
    "password": "password"
}
```
* В ответе будет храниться access токен для дальнейшей авторизации, время истечения access и refresh токенов и id авторизовавшегося аккаунта.
```json
{
    "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjg5OTQzNzc1LCJpYXQiOjE2ODk5NDM0NzUsImp0aSI6ImYxNDIyZmM5OGEzMzRkMzc5MzljNDk0ZWVmNmRiYWQ4IiwidXNlcl9pZCI6MzN9.X5CZfBaNv8gCRMH343djM8vxD1GpOJBfd7Qtg8cKmos",
    "refresh_exp": 300.0,
    "access_exp": 86400.0,
    "account_id": "3476e392-0d6b-417b-9983-491016cba47f"
}
```

***

## Refresh токена
* Отправляется **POST** запрос на **/auth/refresh** с хэдером **Authorization**.

_В Headers:_
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjg5OTQzNzc1LCJpYXQiOjE2ODk5NDM0NzUsImp0aSI6ImYxNDIyZmM5OGEzMzRkMzc5MzljNDk0ZWVmNmRiYWQ4IiwidXNlcl9pZCI6MzN9.X5CZfBaNv8gCRMH343djM8vxD1GpOJBfd7Qtg8cKmos
```
* В ответе будет храниться новый access токен
```
{
    "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjg5OTQ2NTA4LCJpYXQiOjE2ODk5NDYxOTMsImp0aSI6IjVhOTg5YTFlYTIzZDQ5YTM4YmViNzk3M2Y2MWNmNmRiIiwidXNlcl9pZCI6MzN9.JrfSeyxTMKMrKRQpPoq5KYp0VWOVE2KWvijgbI7JCEk"
}
```

***

## Logout пользователя
* Отправляется **POST** запрос на **/auth/logout** с хэдерами **Authorization** и **X-CSRFToken**.
> X-CSRFToken находится в cookies под именем **csrftoken**.

_В Headers:_
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjg5OTQzNzc1LCJpYXQiOjE2ODk5NDM0NzUsImp0aSI6ImYxNDIyZmM5OGEzMzRkMzc5MzljNDk0ZWVmNmRiYWQ4IiwidXNlcl9pZCI6MzN9.X5CZfBaNv8gCRMH343djM8vxD1GpOJBfd7Qtg8cKmos

X-CSRFToken: OWyy53xJXXgPN02Lo18gVsdleB7tUwmd
```

***

# Получение данных через API
## GET запросы
* Все GET запросы отправляются с хэдером **Authorization**.

_В Headers:_
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjg5OTQzNzc1LCJpYXQiOjE2ODk5NDM0NzUsImp0aSI6ImYxNDIyZmM5OGEzMzRkMzc5MzljNDk0ZWVmNmRiYWQ4IiwidXNlcl9pZCI6MzN9.X5CZfBaNv8gCRMH343djM8vxD1GpOJBfd7Qtg8cKmos
```

***

## POST, PUT, DELETE запросы
* Данные запросы отправляются с хэдерами **Authorization** и **X-CSRFToken**.

_В Headers:_
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjg5OTQzNzc1LCJpYXQiOjE2ODk5NDM0NzUsImp0aSI6ImYxNDIyZmM5OGEzMzRkMzc5MzljNDk0ZWVmNmRiYWQ4IiwidXNlcl9pZCI6MzN9.X5CZfBaNv8gCRMH343djM8vxD1GpOJBfd7Qtg8cKmos

X-CSRFToken: OWyy53xJXXgPN02Lo18gVsdleB7tUwmd
```

***

## X-CSRFToken
CSRF токен записывается в cookie после авторизации пользователя через Login.
Он хранится под ключом: csrftoken

file:///home/anna/%D0%98%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BA%D0%B8%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%20%D0%BE%D1%82%202023-07-29%2017-12-29.png
