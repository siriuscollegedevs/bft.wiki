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
  /objects/all:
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
  
  /objects/all/archive:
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

  /object:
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
          description: "Диапозон поля `action`: deleted, modified, created"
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


  /accounts/all:
    get:
      tags:
        - Аккаунты
      summary: Получение всех аккаунтов
      responses:
        '200':
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `null`.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
        '401':
          description: Unauthorized
  
  /accounts/all/archive:
    get:
      tags:
        - Аккаунты
      summary: Получение архива всех аккаунтов
      responses:
        '200':
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `null`.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
        '401':
          description: Unauthorized

  /account:
    post:
      tags:
        - Аккаунты
      summary: Создание нового аккаунта
      requestBody:
        description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `null`.
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Account_post_put'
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
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `null`.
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
        description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `null`. `Поля, которые не обновляются, отсылаются со старыми значениями.`
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Account_post_put'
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
        '204':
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
          description: "Диапазон поля `action`: deleted, modified, created, password_changed. Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу 'Сотрудник охраны КПП1', поля `first_name` и `surname` являются `null`."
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

  /account/expand_search:
    post:
      tags:
        - Аккаунты
      summary: Расширенный поиск по аккаунтам
      requestBody:
        description: При не использовании фильтров значения полей равны `пустой строке`. Диапазон поля role:'administrator', 'manager', 'specialist', 'security_officer'. Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустой строкой`.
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
          
  /account/expand_search/archive:
    post:
      tags:
        - Аккаунты
      summary: Расширенный поиск по архиву аккаунтов (неактивные аккаунты)
      requestBody:
        description: При не использовании фильтров значения полей равны `пустой строке`. Диапазон поля role:'administrator', 'manager', 'specialist', 'security_officer'. Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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
        description: Поле status может быть Администратор или пустая строка. При значении Администратор поле current_password должно быть `пустой`.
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


  /object/accounts:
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
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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
  
  /object/accounts/archive:
    post:
      tags:
        - Объекты и аккаунты
      summary: Поиск сотрудников по переданному объекту (неактивные закрепления)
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
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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

  /account_to_objects:
    get:
      tags:
        - Объекты и аккаунты
      summary: Список сотрудников и закрепленных за ними объектов
      responses:
        '200':
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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
    post:
      tags:
        - Объекты и аккаунты
      summary: Закрепление сотрудника за объектами
      requestBody:
        description: object_ids - список id объектов для закрепления. Если тип аккаунта - сотрудник охраны, отправляется список из одного id. Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
        content:
          application/json:
            schema:
              properties:
                first_name:
                  type: string
                  example: 'Иван'
                last_name:
                  type: string
                  example: 'Иванов'
                surname:
                  type: string
                  example: 'Иванович'
                object_ids:
                  type: array
                  items:
                    type: string
                    format: uuid
        required: true
      responses:
        '201':
          description: created
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /account_to_objects/archive:
    get:
      tags:
        - Объекты и аккаунты
      summary: Архив сотрудников и закрепленных за ними объектов (неактивные закрепления)
      responses:
        '200':
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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
  /account_to_objects/{AccountId}:
    get:
      tags:
        - Объекты и аккаунты
      summary: Получение объектов, закрепленных за аккаунтом
      parameters:
        - name: AccountId
          description: id аккаунта
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Список с id и названием объекта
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
        '400':
          description: Bad request
        '401':
          description: Unauthorized
    put:
      tags:
        - Объекты и аккаунты
      summary: Изменение закрепления сотрудника за объектами
      parameters:
        - name: AccountId
          description: id аккаунта, закрепление которого меняется
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        description: object_ids - список id объектов для закрепления. Если тип аккаунта - сотрудник охраны, отправляется список из одного id
        content:
          application/json:
            schema:
              properties:
                object_ids:
                  type: array
                  items:
                    type: string
                    format: uuid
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
        - Объекты и аккаунты
      summary: Удаление закреплений аккаунта
      parameters:
        - name: AccountId
          description: id аккаунта для удаления закреплений
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: No content
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /account_to_object/expand_search:
    post:
      tags:
        - Объекты и аккаунты
      summary: Расширенные поиск по справочнику закрепления
      requestBody:
        description: objects - список id объектов. При неиспользовании какого-либо поля, в request посылается `пустая строка`. Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
        content:
          application/json:
            schema:
              properties:
                first_name:
                  type: string
                  example: "Иван"
                last_name:
                  type: string
                  example: "Иванов"
                surname:
                  type: string
                  example: "Иванович"
                objects:
                  type: array
                  items:
                    type: string
                    format: uuid
      responses:
        '200':
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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
  
  /account_to_object/expand_search/archive:
    post:
      tags:
        - Объекты и аккаунты
      summary: Расширенные поиск по архиву справочника закрепления
      requestBody:
        description: objects - список id объектов. При неиспользовании какого-либо поля, в request посылается `пустая строка`. Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
        content:
          application/json:
            schema:
              properties:
                first_name:
                  type: string
                  example: "Иван"
                last_name:
                  type: string
                  example: "Иванов"
                surname:
                  type: string
                  example: "Иванович"
                objects:
                  type: array
                  items:
                    type: string
                    format: uuid
      responses:
        '200':
          description: Если аккаунт общего типа, в `last_name` записывается название аккаунта по типу "Сотрудник охраны КПП1", поля `first_name` и `surname` являются `пустыми строками`.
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

  /request/requests:
    post:
      tags:
        - Заявки
      summary: Просмотр заявок по объектам
      requestBody:
        description: Список id объектов для просмотра их заявок. Если тип аккаунта сотрудник охраны, передается список из 1 id.
        content:
          application/json:
            schema:
              type: object
              properties:
                ids:
                  type: array
                  items:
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
                  properties:
                    id:
                      type: string
                      format: uuid
                    timestamp:
                      type: string
                      format: date
                    code:
                      type: integer
                      example: 123
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /request/archive:
    post:
      tags:
        - Заявки
      summary: Просмотр архива заявок
      requestBody:
        description: Список id объектов для просмотра их заявок. Если тип аккаунта сотрудник охраны, передается список из 1 id.
        content:
          application/json:
            schema:
              type: object
              properties:
                ids:
                  type: array
                  items:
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
                  properties:
                    id:
                      type: string
                      format: uuid
                    timestamp:
                      type: string
                      format: date
                    code:
                      type: integer
                      example: 123
        '400':
          description: Bad request
        '401':
          description: Unauthorized

  /request/create:
    post:
      tags:
        - Заявки
      summary: Создание заявки
      requestBody:
        description: id объекта, для которого создается заявка
        content:
          application/json:
            schema:
              type: object
              properties:
                object_ids:
                  type: array
                  items:
                    type: string
                    format: uuid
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
                    code:
                      type: integer
                      example: 123
                    timestamp:
                      type: string
                      format: date
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  
  /request/change_status/{RequestId}:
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
        description: Диапазон поля status - "canceled", "closed". Поле `reason` обязательно при `status = canceled`.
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
          description: success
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
          description: Поля не соответствующего типа записи равны `пустым строкам`. В случае разового пропуска поле to_date равно полю from_date. `Работает также в роли истории заявки. Отображаются только удаленные, аннулированные, погашенные или истекшие записи заявки`.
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

  /request/{RequestId}:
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
          description: Поля не соответствующего типа заявки равны `пустой строке`. В случае разового пропуска поле to_date равно полю from_date.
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
        '204':
          description: no content
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  /request/information/{RequestId}:
    get:
      tags:
        - Заявки
      summary: Просмотр заявки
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
          description: object_ids - id объектов, закрепленных за данной заявкой
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  timestamp:
                      type: string
                      format: datetime
                      example: '2019-09-08 09:12:12.473393'
                  code:
                    type: integer
                    example: 123
                  object_ids:
                    type: array
                    items:
                      type: string
                      format: uuid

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
        description: Диапазон поля status - "canceled", "closed". Поле `reason` обязательно при `status = "canceled"`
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
    get:
      tags:
        - Записи
      summary: Просмотр записи
      parameters:
        - name: RecordId
          in: path
          description: id заявки
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Поля не соответствующего типа заявки равны `пустой строке`. В случае разового пропуска поле to_date равно полю from_date. Диапазон поля type - for_once, for_long_time. Диапзон поля action - deleted, canceled - аннулирована, outdated - истек срок действия, modified, created, closed - погашена.
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    format: uuid
                  timestamp:
                    type: string
                    format: datetime
                    example: '2019-09-08 09:12:12.473393'
                  action:
                    type: string
                    example: 'created'
                  car_number:
                    type: string
                    example: 'У569ТО'
                  car_brand:
                    type: string
                    example: 'someCarBrand'
                  car_model:
                    type: string
                    example: 'someCarModel'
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
                    example: '2023-09-08'
                  to_date:
                    type: string
                    format: datetime
                    example: '2023-09-08'
                  note:
                    type: string
                    example: 'SomeNote'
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
        '204':
          description: successful operation
        '400':
          description: Bad request
        '401':
          description: Unauthorized
    put:
      tags:
        - Записи
      summary: Изменение записи
      parameters:
        - name: RecordId
          in: path
          required: true
          description: id записи
          schema:
            type: string
            format: uuid
      requestBody:
        description: Поля не соответствующего типа записи должны быть равны `пустой стрроке`. В случае разового пропуска поле to_date равно полю from_date. Диапазон поля type - for_once, for_long_time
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
                  example: '2023-09-08'
                to_date:
                  type: string
                  format: datetime
                  example: '2023-09-08'
                note:
                  type: string
                  example: 'SomeNote'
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
          description: "Диапазон поля `action`: deleted, canceled - аннулирована, outdated - истек срок действия, modified, created, closed - погашена. Поля не соответствующего типа заявки должны быть равны `пустой строке`. В случае разового пропуска поле to_date равно полю from_date. Диапазон поля type - for_once, for_long_time."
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
                    objects:
                      type: array
                      items:
                        type: string
                        example: "ГМЦ"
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
                      example: '2023-09-08'
                    to_date:
                      type: string
                      format: datetime
                      example: '2023-09-08'
                    note:
                      type: string
                      example: 'SomeNote'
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
        description: Диапазон поля type - 'for_once', 'for_long_time'.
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
        description: Диапазон поля type - 'for_once', 'for_long_time'.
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

  /request/expand_search:
    post:
      tags:
        - Заявки
      summary: Расширенный поиск по заявкам
      requestBody:
        description: При не использовании фильтров значения полей равны `пустой строке`. Диапазон поля type:'for_once', 'for_long_time'. При значении "for_once" поле to_date равняется полю from_date.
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
                  objects:
                    type: array
                    items:
                      type: string
                      format: uuid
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
                    example: '2023-09-08'
                  to_date:
                    type: string
                    format: datetime
                    example: '2023-09-08'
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
                  type: object
                  properties:
                    request_id:
                      type: string
                      format: uuid
                    code:
                      type: integer
                      example: 123
                    id:
                      type: string
                      format: uuid
                    car_number:
                      type: string
                      example: 'У569ТО'
                    car_brand:
                      type: string
                      example: 'someCarBrand'
                    car_model:
                      type: string
                      example: 'someCarModel'
                    objects:
                      type: array
                      items:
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
                      example: '2023-09-08'
                    to_date:
                      type: string
                      format: datetime
                      example: '2023-09-08'
                    note:
                      type: string
                      example: 'SomeNote'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  /request/expand_search/archive:
    post:
      tags:
        - Заявки
      summary: Расширенный поиск по заявкам
      requestBody:
        description: При не использовании фильтров значения полей равны `пустой строке`. Диапазон поля type:'for_once', 'for_long_time'. При значении "for_once" поле to_date равняется полю from_date.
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
                  objects:
                    type: array
                    items:
                      type: string
                      format: uuid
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
                    example: '2023-09-08'
                  to_date:
                    type: string
                    format: datetime
                    example: '2023-09-08'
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
                  type: object
                  properties:
                    request_id:
                      type: string
                      format: uuid
                    code: 
                      type: integer
                      example: 123
                    id:
                      type: string
                      format: uuid
                    car_number:
                      type: string
                      example: 'У569ТО'
                    car_brand:
                      type: string
                      example: 'someCarBrand'
                    car_model:
                      type: string
                      example: 'someCarModel'
                    objects:
                      type: array
                      items:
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
                      example: '2023-09-08'
                    to_date:
                      type: string
                      format: datetime
                      example: '2023-09-08'
                    note:
                      type: string
                      example: 'SomeNote'
        '400':
          description: Bad request
        '401':
          description: Unauthorized
  /request/records:
    delete:
      tags:
        - Записи
      summary: Удаление нескольких записей
      requestBody:
        description: Список id записей для удаления.
        content:
            application/json:
              schema:
                type: object
                properties:
                  ids:
                    type: array
                    items:
                      type: string
                      format: uuid
      responses:
        '204':
          description: no content
        '400':
          description: bad request
        '401':
          description: Unauthorized

  /auth/login:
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
                  
        '400':
          description: невалидные данные

  /auth/logout:
    post:
      tags:
        - Аутентификация
      summary: Выход из аккаунта
      description: Запррос отправляется с хэдером X-CSRFToken и cookie csrftoken
      responses:
        '200':
          description: усрешный выход
        '400':
          description: невалидные данные

  /auth/refresh:
    post:
      tags:
        - Аутентификация
      summary: Обновление access токена
      responses:
        '200':
          description: В cookie передается refresh токен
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
  /auth/clear:
    get:
      tags:
        - Аутентификация
      summary: Очистка cookie браузера
      responses:
        '200':
          description: В cookie передается refresh токен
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
    Account_post_put:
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
        car_number:
          type: string
          example: 'У569ТО'
        car_brand:
          type: string
          example: 'someCarBrand'
        car_model:
          type: string
          example: 'someCarModel'
        objects:
          type: array
          items:
            type: string
            example: "ГМЦ"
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
          example: '2023-09-08'
        to_date:
          type: string
          format: datetime
          example: '2023-09-08'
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
          example: '2023-09-08'
        to_date:
          type: string
          format: datetime
          example: '2023-09-08'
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
          example: '2023-09-08'
        to_date:
          type: string
          format: datetime
          example: '2023-09-08'
        note:
          type: string
          example: 'SomeNote'
```