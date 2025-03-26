Настройка проекта предполагает использование Spring Framework, PostgreSQL в качестве базы данных и Liquibase для управления миграциями базы данных. 

## 1. Основные параметры приложения

``` properties
app.name=@app.name@
app.description=@app.description@
app.version=@app.version@
```
Эти параметры могут быть заменены на реальные значения при сборке проекта. Обычно они используются для настройки метаданных приложения. Убедитесь, что в вашем проекте есть механизм для замены этих значений (например, с помощью Maven или Gradle).

## 2. Уровень логирования

```properties
logging.level.org.springframework.web=DEBUG
```

## 3. Настройки для загрузки изображений

```properties
image.upload.dir=/images
image.base.url=http://localhost:8080

```
```image.upload.dir``` указывает на директорию, куда будут загружаться изображения. Убедитесь, что эта директория существует и доступна для записи.

```image.base.url``` — это базовый URL для доступа к загруженным изображениям. Убедитесь, что ваш сервер настроен для обслуживания статических файлов из этой директории.

## 4. Настройки Liquibase

```properties
#Liquibase
spring.liquibase.enabled=true
spring.liquibase.change-log=classpath:db/changelog/db.changelog-master.xml
```

Убедитесь, что у вас есть файл ```db.changelog-master.xml``` в указанной директории. Этот файл должен содержать все изменения схемы базы данных, которые Liquibase будет применять.

Liquibase автоматически применит миграции при запуске приложения, если spring.liquibase.enabled установлено в ```true```.

## 5. Настройки для PostgreSQL

```properties
#PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/shop
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver
```

Убедитесь, что PostgreSQL установлен и запущен на вашем локальном компьютере.

Проверьте, что база данных ```shop``` существует. Если нет, создайте её.

Убедитесь, что указанные имя пользователя и пароль правильные и имеют необходимые права доступа к базе данных.

## 6. Настройки Hibernate

```properties
#Hibernate
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

```spring.jpa.hibernate.ddl-auto=validate``` означает, что Hibernate будет проверять соответствие схемы базы данных и сущностей, но не будет вносить изменения. Если вы хотите, чтобы Hibernate автоматически создавал или обновлял схему, вы можете изменить это значение на update или create.

```spring.jpa.show-sql=true``` позволяет видеть SQL-запросы, которые выполняет Hibernate, что полезно для отладки.

```spring.jpa.properties.hibernate.format_sql=true``` форматирует SQL-запросы для лучшей читаемости в логах.

```spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect``` указывает Hibernate, что вы используете PostgreSQL.

## 7. Общие шаги по настройке проекта

* Создайте проект: Используйте Spring Initializr или другой инструмент для создания нового проекта Spring Boot с необходимыми зависимостями (Spring Web, Spring Data JPA, PostgreSQL Driver, Liquibase).

* Добавьте зависимости: Убедитесь, что в вашем pom.xml (для Maven) или build.gradle (для Gradle) добавлены необходимые зависимости для Spring Boot, JPA, PostgreSQL и Liquibase.

* Создайте базу данных: Убедитесь, что база данных PostgreSQL запущена и создана база данных shop.

* Настройте файл application.properties: Скопируйте предоставленный вами код в файл src/main/resources/application.properties вашего проекта.

* Создайте структуру каталогов для Liquibase: Создайте папку db/changelog в src/main/resources и добавьте файл db.changelog-master.xml с необходимыми миграциями.

* Запустите приложение: Запустите ваше Spring Boot приложение. При старте оно должно подключиться к базе данных, применить миграции Liquibase и начать работу.