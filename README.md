# CRUD приложение на Spring MVC + Hibernate

Простое веб-приложение для работы со списком пользователей.
Можно посмотреть всех пользователей, добавить нового, изменить и удалить.

## Технологии

- Java 17
- Spring MVC 6
- Hibernate 6 (EntityManager)
- Thymeleaf
- Hibernate Validator
- MySQL
- Maven
- Apache Tomcat 10

## Как запустить

1. Установить MySQL и поменять логин и пароль в файле `src/main/resources/db.properties`.
   База `crud_db` и таблица `users` создадутся сами.
2. Собрать проект:
   ```
   mvn clean package
   ```
3. Добавить в IntelliJ IDEA конфигурацию Tomcat 10 (Run -> Edit Configurations -> Tomcat Server -> Local),
   на вкладке Deployment выбрать артефакт `crud-app:war exploded`, Application context поставить `/`.
4. Запустить и открыть http://localhost:8080/users

Или скопировать `target/crud-app.war` в папку `webapps` Tomcat и открыть http://localhost:8080/crud-app/users

## Страницы

- `/users` - список пользователей
- `/users/new` - добавление пользователя
- `/users/edit?id=1` - изменение пользователя

Сгенерировал с помощью ИИ