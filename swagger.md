```yaml
openapi: 3.0.3
info:
  title: BFT
  version: 1.0.11
  description: "Все запросы отправляются с хэдером `Authorization: Bearer access_token`"
tags:
  - name: Объекты
    description: Действия с объектами
  - name: Аккаунты
    description: Действия с аккаунтами
  - name: Объекты и аккаунты
    description: действия на странице закрепления сотрудников за объектами
  - name: Заявки
    description: Действия с заявками
  - name: Аутентификация
    description: Аутентификация пользователей


paths:
  /objects/:
    get:
      tags:
        - Объекты
      summary: Получение всех объектов
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  properties:
                    id:
                      type: string
                      format: uuid
                    name:
                      type: string
                      example: 'ГМЦ'
        '401':
          description: Unauthorized
  
  /objects/archive/:
    get:
      tags:
        - Объекты
      summary: Получение архива всех объектов
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  properties:
                    id:
                      type: string
                      format: uuid
                    name:
                      type: string
                      example: 'ГМЦ'
        '401':
          description: Unauthorized

  /object/:
    post:
      tags:
        - Объекты
      summary: Создание нового объекта
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  example: 'ГМЦ'
        required: true
      responses:
        '201':
          description: successful operation
        '401':
          description: Unauthorized

  /object/{ObjectId}:
    get:
      tags:
        - Объекты
      summary: Получение объекта
      parameters:
        - name: ObjectId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  name:
                    type: string
                    example: 'ГМЦ'
        '401':
          description: Unauthorized
    put:
      tags:
        - Объекты
      summary: Изменение объекта
      parameters:
        - name: ObjectId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: новое название
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  example: 'ГМЦ'
        required: true
      responses:
        '200':
          description: successful operation
        '400':
          description: Invalid id
        '409':
          description: Name is already in use
        '401':
          description: Unauthorized

    delete:
      tags:
        - Объекты
      summary: Удаление объекта
      parameters:
        - name: ObjectId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: successful operation
        '400':
          description: Invalid id
        '401':
          description: Unauthorized

  /object/history/{ObjectId}:
    get:
      tags:
        - Объекты
      summary: История объекта
      parameters:
        - name: ObjectId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ObjectHistory'
        '400':
          description: Invalid id
        '401':
          description: Unauthorized


  /accounts/:
    get:
      tags:
        - Аккаунты
      summary: Получение всех аккаунтов
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
        '401':
          description: Unauthorized
  
  /accounts/archive/:
    get:
      tags:
        - Аккаунты
      summary: Получение архива всех аккаунтов
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
        '401':
          description: Unauthorized

  /account/:
    post:
      tags:
        - Аккаунты
      summary: Создание нового аккаунта
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Account_post'
        required: true
      responses:
        '201':
          description: Created
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /account/{AccountId}:
    get:
      tags:
        - Аккаунты
      summary: Получение аккаунта
      parameters:
        - name: AccountId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: object
                properties:
                  role:
                    type: string
                    example: 'administrator'
                  first_name:
                    type: string
                    example: 'Иван'
                  surname:
                    type: string
                    example: 'Иванов'
                  last_name:
                    type: string
                    example: 'Петрушка'
                  username:
                    type: string
                    example: 'vanyaPopov'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
    put:
      tags:
        - Аккаунты
      summary: Обновление аккаунта
      parameters:
        - name: AccountId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Account_put'
        required: true
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized
    delete:
      tags:
        - Аккаунты
      summary: Удаление aккаунта
      parameters:
        - name: AccountId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /account/history/{AccountId}:
    get:
      tags:
        - Аккаунты
      summary: История аккаунта
      parameters:
        - name: AccountId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/AccountHistory'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /account/expand_search/:
    post:
      tags:
        - Аккаунты
      summary: Расширенный поиск по аккаунтам
      requestBody:
        description: При не использовании фильтров значения полей равны пустой строке. Диапазон поля role:'administrator', 'manager', 'specialist', 'security_officer'.
        content:
          application/json:
            schema:
              type: object
              properties:
                role:
                  type: string
                  example: 'administrator'
                first_name:
                  type: string
                  example: 'Иван'
                surname:
                  type: string
                  example: 'Иванович'
                last_name:
                  type: string
                  example: 'Петрушка'
                username:
                  type: string
                  example: 'vanyaPopov'
        required: true
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /account/change_pswd/{AccountId}:
    post:
      tags:
        - Аккаунты
      summary: Изменение пароль пользователем
      parameters:
        - name: AccountId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: Поле status может быть Администратор или пустая строка. При значении Администратор поле current_password должно быть пустой строкой.
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  example: 'administrator'
                current_password:
                  type: string
                  example: '1298dhb'
                new_password:
                  type: string
                  example: '1049njdc'
        required: true
      responses:
        '200':
          description: Пароль успешно изменен
        '400':
          description: Ошибка
        '401':
          description: Unauthorized


  /object/accounts/:
    post:
      tags:
        - Объекты и аккаунты
      summary: Поиск сотрудников по переданному объекту
      requestBody:
        description: список объектов для поиска сотрудников
        content:
          application/json:
            schema:
              properties:
                ids:
                  type: array
                  items:
                    type: string
                    format: uuid
        required: true
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /account_to_objects/:
    get:
      tags:
        - Объекты и аккаунты
      summary: Список сотрудников и закрепленных за ними объектов
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/account_to_objects'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
          
  /account_to_objects/history/{AccountId}:
    get:
      tags:
       - Объекты и аккаунты
      summary: История закрепления сотрудника за объектами
      parameters:
        - name: AccountId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                      format: uuid
                    action:
                      type: string
                      example: "changed"
                    role:
                      type: string
                      example: 'administrator'
                    first_name:
                      type: string
                      example: 'Иван'
                    surname:
                      type: string
                      example: 'Иванов'
                    last_name:
                      type: string
                      example: 'Петрушка'
                    username:
                      type: string
                      example: 'vanyaPopov'
                    modified_by:
                      type: string
                      example: "username1"
                    objects:
                      type: array
                      items:
                        type: string
                        example: 'ГМЦ'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/requests/:
    get:
      tags:
        - Заявки
      summary: Просмотр заявок
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  properties:
                    id:
                      type: string
                      format: uuid
                    timestemp:
                      type: string
                      format: datetime
                      example: '2019-09-08 09:12:12.473393'
                    code:
                      type: string
                      example: '123asd'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /request/requests/archive/:
    get:
      tags:
        - Заявки
      summary: Просмотр архива заявок
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  properties:
                    id:
                      type: string
                      format: uuid
                    timestemp:
                      type: string
                      format: datetime
                      example: '2019-09-08 09:12:12.473393'
                    code:
                      type: string
                      example: '123asd'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/request/:
    post:
      tags:
        - Заявки
      summary: Создание заявки
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                properties:
                    id:
                      type: string
                      format: uuid
                    timestemp:
                      type: string
                      format: datetime
                      example: '2019-09-08 09:12:12.473393'
                    code:
                      type: string
                      example: '123asd'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /request/request/change_status/{RequestId}:
    put:
      tags:
        - Заявки
      summary: Изменение статуса заявки (погашение,аннулирование)
      parameters:
        - name: RequestId
          in: path
          description: id заявки
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: Поле `reason` обязательно при `status = canceled`
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  example: "canceled"
                reason:
                  type: string
                  example: "some reason"
                
      responses:
        '200':
          description: Поле `reason` обязательно при `status = canceled`
          content:
            application/json:
              schema:
                properties:
                    id:
                      type: string
                      format: uuid
                    timestemp:
                      type: string
                      format: datetime
                      example: '2019-09-08 09:12:12.473393'
                    code:
                      type: string
                      example: '123asd'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /request/records/archive/{RequestId}:
    get:
      tags:
        - Записи
      summary: Просмотр архива записей конкретной заявки
      parameters:
        - name: RequestId
          in: path
          description: id заявки
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Поля не соответствующего типа записи должны быть равны пустой строке. В случае разового пропуска поле to_date равно пустой строке. ` Работает также в роли истории заявки. Отображаются только удаленные, аннулированные, погашенные или истекшие записи заявки`.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Record'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/request/{RequestId}:
    get:
      tags:
        - Заявки
      summary: Просмотр записей заявки
      parameters:
        - name: RequestId
          in: path
          description: id заявки
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Поля не соответствующего типа заявки должны быть равны пустой строке. В случае разового пропуска поле to_date равно пустой строке.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Record'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
    delete:
      tags:
        - Заявки
      summary: Удаление заявки
      parameters:
        - name: RequestId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/record/change_status/{RecordId}:
    put:
      tags:
        - Записи
      summary: Изменение статуса записи (погашение, аннулирование)
      parameters:
        - name: RecordId
          in: path
          description: id записи
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: Диапазон поля status - "canceled", "closed", "active". Поле `reason` обязательно при `status = "canceled"`.
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  example: 'canceled'
                reason:
                  type: string
                  example: "some reason"
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/record/{RecordId}:
    delete:
      tags:
        - Записи
      summary: удаление записи
      parameters:
        - name: RecordId
          in: path
          description: id записи
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized
          
  /request/record/history/{RecordId}:
    get:
      tags:
        - Записи
      summary: Просмотр истории конкретной записи
      parameters:
        - name: RecordId
          in: path
          description: id записи
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Поля не соответствующего типа заявки должны быть равны пустой строке. В случае разового пропуска поле to_date равно пустой строке.
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    timestemp:
                      type: string
                      format: datetime
                      example: '2019-09-08 09:12:12.473393'
                    action:
                      type: string
                      example: 'modified'
                    car_number:
                      type: string
                      example: 'У569ТО'
                    car_brand:
                      type: string
                      example: 'someCarBrand'
                    car_model:
                      type: string
                      example: 'someCarModel'
                    modified_by:
                      type: string
                      example: 'username1'
                    object:
                      type: string
                      example: 'ГМЦ'
                    type:
                      type: string
                      example: 'for_once'
                    first_name:
                      type: string
                      example: 'Иван'
                    surname:
                      type: string
                      example: 'Иванов'
                    last_name:
                      type: string
                      example: 'Петрушка'
                    from_date:
                      type: string
                      format: datetime
                      example: '2023-09-08 09:12:12.473393'
                    to_date:
                      type: string
                      format: datetime
                      example: '2023-09-08 09:12:12.473393'
                    note:
                      type: string
                      example: 'SomeNote'
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/record/human/{RecordId}:
    put:
      tags:
        - Записи
      summary: Изменение записи типа "Человек"
      parameters:
        - name: RecordId
          in: path
          required: true
          description: id записи
          schema:
            type: string
            format: uuid
      requestBody:
        description: Поля timestemp и modified_by являются обязательными, все остальные в случае не изменения должны быть равны пустой строке. В случае разового пропуска поле to_date равно пустой строке.
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecordVehicle'
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  /request/record/human/{RequestId}:
    post:
      tags:
        - Записи
      summary: Добавление записи на человека в существующую заявку
      parameters:
        - name: RequestId
          in: path
          description: id заявки
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecordHuman'
      responses:
        '200':
          description: successful operation
        '400':
          description: bad request
        '401':
          description: Unauthorized

  /request/record/car/{RecordId}:
    put:
      tags:
        - Записи
      summary: Изменение записи типа "Автомобиль"
      parameters:
        - name: RecordId
          in: path
          required: true
          description: id записи
          schema:
            type: string
            format: uuid
      requestBody:
        description: Поля timestemp и modified_by являются обязательными, все остальные в случае не изменения должны быть равны пустой строке. В случае разового пропуска поле to_date равно пустой строке.
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecordVehicle'
      responses:
        '200':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  /request/record/car/{RequestId}:
    post:
      tags:
        - Записи
      summary: Добавление записи на машину в существующую заявку
      parameters:
        - name: RequestId
          in: path
          description: id заявки
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: Данные для добавления в заявку
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecordVehicle'
      responses:
        '200':
          description: successful operation
        '400':
          description: bad request
        '401':
          description: Unauthorized

  /request/request/expand_search:
    post:
      tags:
        - Заявки
      summary: Расширенный поиск по заявкам
      requestBody:
        description: При не использовании фильтров значения полей равны пустой строке. Диапазон поля type:'for_once', 'for_long_time'. При значении "for_once" поле to_date являетьс пустой стракой.
        content:
            application/json:
              schema:
                type: object
                properties:
                  car_number:
                    type: string
                    example: 'У569ТО'
                  car_brand:
                    type: string
                    example: 'someCarBrand'
                  car_model:
                    type: string
                    example: 'someCarModel'
                  object:
                    type: string
                    example: 'ГМЦ'
                  type:
                    type: string
                    example: 'for_once'
                  first_name:
                    type: string
                    example: 'Иван'
                  surname:
                    type: string
                    example: 'Иванов'
                  last_name:
                    type: string
                    example: 'Петрушка'
                  from_date:
                    type: string
                    format: datetime
                    example: '2023-09-08 09:12:12.473393'
                  to_date:
                    type: string
                    format: datetime
                    example: '2023-09-08 09:12:12.473393'
                  note:
                    type: string
                    example: 'SomeNote'
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  type: array
                  items:
                    type: object
                    properties:
                      request_id:
                        type: string
                        format: uuid
                      id:
                        type: string
                        format: uuid
                      timestemp:
                        type: string
                        format: datetime
                        example: '2019-09-08 09:12:12.473393'
                      status:
                        type: string
                        example: 'canceled'
                      car_number:
                        type: string
                        example: 'У569ТО'
                      car_brand:
                        type: string
                        example: 'someCarBrand'
                      car_model:
                        type: string
                        example: 'someCarModel'
                      modified_by:
                        type: string
                        example: 'username1'
                      object:
                        type: string
                        example: 'ГМЦ'
                      type:
                        type: string
                        example: 'for_once'
                      first_name:
                        type: string
                        example: 'Иван'
                      surname:
                        type: string
                        example: 'Иванов'
                      last_name:
                        type: string
                        example: 'Петрушка'
                      from_date:
                        type: string
                        format: datetime
                        example: '2023-09-08 09:12:12.473393'
                      to_date:
                        type: string
                        format: datetime
                        example: '2023-09-08 09:12:12.473393'
                      note:
                        type: string
                        example: 'SomeNote'
        '400':
          description: Bad request
        '401':
          description: Unauthorized


  /auth/login/:
    post:
      tags:
        - Аутентификация
      summary: Авторизация зарегистрированного пользователя в приложении
      requestBody:
        description: Логин и пароль зарегистрированного пользователя
        content:
          application/json:
              schema:
                type: object
                properties:
                  username:
                    type: string
                    example: "username1"
                  password:
                    type: string
                    example: "knkn13km3k1m3"
      responses:
        '200':
          description: успешная авторизация
          content:
            application/json:
              schema:
                type: object
                properties:
                  account_id:
                    type: string
                    format: uuid
                  access:
                    type: string
                    example: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
                  access_exp:
                    type: integer
                    example: 300
                  refresh_exp:
                    type: integer
                    example: 86400
                  
        '400':
          description: невалидные данные

  /auth/logout/:
    post:
      tags:
        - Аутентификация
      summary: Выход из аккаунта
      requestBody:
        description: refresh token для добавления в blacklist
        content:
          application/json:
              schema:
                type: object
                properties:
                  refresh_token:
                    type: string
                    example: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
      responses:
        '200':
          description: усрешный выход
        '400':
          description: невалидные данные

  /auth/refresh/:
    post:
      tags:
        - Аутентификация
      summary: Обновление access токена
      requestBody:
        description: refresh токен для обновления access токена
        content:
          application/json:
              schema:
                type: object
                properties:
                  refresh:
                    type: string
                    example: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
      responses:
        '200':
          description: получение access токена
          content:
            application/json:
              schema:
                 type: object
                 properties:
                  access:
                    type: string
                    example: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
        '400':
          description: невалидные данные

security:
  - bearerAuth: []

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT  
  schemas:
    ObjectHistory:
      type: object
      properties:
        name:
          type: string
          example: 'ГМЦ'
        version:
          type: integer
          example: 3
        timestamp:
          type: string
          format: datetime
          example: '2019-09-08 09:12:12.473393'
        action:
          type: string
          example: 'changed'
        modified_by:
          type: string
          example: 'username1'
    Account:
      type: object
      properties:
        id:
          type: string
          format: uuid
        role:
          type: string
          example: 'administrator'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        username:
          type: string
          example: 'vanyaPopov'
    Account_post:
      type: object
      properties:
        role:
          type: string
          example: 'administrator'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        username:
          type: string
          example: 'vanyaPopov'
        password:
          type: string
          example: '123sdf'
        
    Account_put:
      type: object
      properties:
        role:
          type: string
          example: 'administrator'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        username:
          type: string
          example: 'vanyaPopov'
        password:
          type: string
          example: '123sdf'
    AccountHistory:
      type: object
      properties:
        role:
          type: string
          example: 'administrator'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        username:
          type: string
          example: 'vanyaPopov'
        timestamp:
          type: string
          format: datetime
          example: '2019-09-08 09:12:12.473393'
        action:
          type: string
          example: 'changed'
        modified_by:
          type: string
          example: 'username1'
    account_to_objects:
      type: object
      properties:
        id:
          type: string
          format: uuid
        role:
          type: string
          example: 'administrator'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        username:
          type: string
          example: 'vanyaPopov'
        objects:
          type: array
          items:
            type: string
            example: 'ГМЦ'
    Record:
      type: object
      properties:
        id:
          type: string
          format: uuid
        timestemp:
          type: string
          format: datetime
          example: '2019-09-08 09:12:12.473393'
        car_number:
          type: string
          example: 'У569ТО'
        car_brand:
          type: string
          example: 'someCarBrand'
        car_model:
          type: string
          example: 'someCarModel'
        modified_by:
          type: string
          example: 'username1'
        object:
          type: string
          example: 'ГМЦ'
        type:
          type: string
          example: 'for_once'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        from_date:
          type: string
          format: datetime
          example: '2023-09-08 09:12:12.473393'
        to_date:
          type: string
          format: datetime
          example: '2023-09-08 09:12:12.473393'
        note:
          type: string
          example: 'SomeNote'
    RecordHuman:
      type: object
      properties:
        type:
          type: string
          example: 'for_once'
        first_name:
          type: string
          example: 'Иван'
        surname:
          type: string
          example: 'Иванов'
        last_name:
          type: string
          example: 'Петрушка'
        from_date:
          type: string
          format: datetime
          example: '2023-09-08 09:12:12.473393'
        to_date:
          type: string
          format: datetime
          example: '2023-09-08 09:12:12.473393'
        note:
          type: string
          example: 'SomeNote'
    RecordVehicle:
      type: object
      properties:
        type:
          type: string
          example: 'for_once'
        car_number:
          type: string
          example: 'У569ТО'
        car_brand:
          type: string
          example: 'someCarBrand'
        car_model:
          type: string
          example: 'someCarModel'
        from_date:
          type: string
          format: datetime
          example: '2023-09-08 09:12:12.473393'
        to_date:
          type: string
          format: datetime
          example: '2023-09-08 09:12:12.473393'
        note:
          type: string
          example: 'SomeNote'
```