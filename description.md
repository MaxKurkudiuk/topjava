#### Розробка повнофункціонального Spring/JPA Enterprise застосунку з авторизацією та правами доступу на основі ролей з використанням <a href="https://zeroturnaround.com/rebellabs/java-tools-and-technologies-landscape-2016/" target="_blank">найбільш популярних інструментів і технологій Java</a>: Maven, Spring MVC, Security, JPA(Hibernate), REST(Jackson), Bootstrap (css,js), datatables, jQuery + plugins, Java 8 Stream and Time API і збереженням у базах даних Postgresql і HSQLDB.

-  Основна увага буде приділятися способам вирішення численних проблем розробки в Spring/JPA, а також структурному (гарному і надійному) java кодуванню й архітектурі застосунку.
-  Кожна ітерація проекту закріплюється домашнім завданням з реалізації схожої функціональності. Наступне заняття починається з розбору домашніх завдань.
-  Велика увага приділяється тестуванню коду: у проекті більше 100 JUnit тестів.
-  Незважаючи на відносно невеликий розмір, застосунок розробляється з нуля як великий проект (наприклад, ми використовуємо кеш 2-го рівня Hibernate, налаштовуємо Jackson для роботи з ледачим завантаженням
Hibernate, робимо конвертори для типів LocalDateTime (Java 8 time API).
            Розбираються архітектурні патерни: шари застосунку і як правильно розбивати логіку по шарах, коли потрібно застосовувати Data Transfer Object.
            Тобто на виході отримується не навчальний проект, а добре масштабований шаблон для великого проекту на всіх пройдених технологіях.
-   Велика увага приділяється деталям: популяція бази, використання транзакційності, тести сервісів і REST
            контролерів, налаштування EntityManagerFactory,
            вибір реалізації пула коннектів. Особлива увага приділяється роботі з базою: через Spring JDBC, Spring ORM і
            Spring Data Jpa.
-   Використовуються найпопулярніші на сьогодні фреймворки: Maven, Spring Security 4
            разом із Spring Security Test, найбільш зручний для роботи з базою проект Spring Data Jpa, бібліотека логування logback, що реалізує SLF4J, повсюдно використовуваний Bootstrap і jQuery.

#### <a href="http://topjava.herokuapp.com/" target=_blank>Демо розроблюваного застосунку</a>

## План проекту (посилання на деякі теми відкриті для перегляду)
### Архітектура проекту. Персистентність.
-  <a href="https://drive.google.com/file/d/0B9Ye2auQ_NsFSUNrdVc0bDZuX2s">Системи керування версіями</a>
-  <a href="http://www.youtube.com/watch?v=_PDIVhEs6TM">Java 8: Lambda</a>, Stream API
-  Огляд використовуваних у проекті технологій і інструментів.
-  <a href="https://drive.google.com/open?id=0B9Ye2auQ_NsFSlZMTXBJRXJpakU">Інструмент збірки Maven.</a>
-  WAR. Веб-контейнер Tomcat. Сервлети.
-  Логування.
-  Огляд стандартних бібліотек. Apache Commons, Guava
-  Шари застосунку. Створення каркасу застосунку.
-  Огляд Spring Framework. Spring Context.
-  Тестування через JUnit.
-  <a href="https://drive.google.com/file/d/0B9Ye2auQ_NsFai1veG9qaFZlZ2s/view">Spring Test</a>
-  Бази даних. PostgreSQL. Огляд NoSQL і Java persistence solution без ORM.
-  Налаштування Database в IDEA.
-  Скрипти ініціалізації бази. Spring Jdbc Template.
-  <a href="https://drive.google.com/file/d/0B9Ye2auQ_NsFU0Z2R190eDllYmM/view">Spring: ініціалізація і популювання DB</a>
-  ORM. Hibernate. JPA.
- [Тестування JPA сервісу через AssertJ](https://www.youtube.com/watch?v=BlyaXT6tOaw)
-  Підтримка HSQLDB
-  Транзакції
-  Профілі Maven і Spring
-  <a href="https://drive.google.com/open?id=0B9Ye2auQ_NsFTWJOdHduOWtNcTA">Пул коннектів</a>
-  Spring Data JPA
-  Кеш Hibernate

### Розробка WEB
-  Spring кеш
-  Spring Web
-  JSP, JSTL, i18n
-  Tomcat maven plugin. JNDI
-  Spring Web MVC
-  Spring Internationalization
-  Тестування Spring MVC
-  REST контролери
-  Тестування REST контролерів. Jackson.
-  jackson-datatype-hibernate. Тестування через матчери.
-  Тестування через SoapUi. UTF-8
-  WebJars.
-  Bootstrap. jQuery datatables.
-  AJAX. jQuery. Notifications.
-  Spring Security
-  Spring Binding/Validation
-  Робота з datatables через Ajax.
-  Spring Security Test
- [Кастомізація JSON (@JsonView) і валідації (groups)](https://drive.google.com/open?id=0B9Ye2auQ_NsFRTFsTjVHR2dXczA)
-  Encoding password
-  <a href="https://drive.google.com/file/d/0B9Ye2auQ_NsFNDlPZGdUNThzNUU/view">CSRF (додавання в проект захисту від міжсайтової підробки запиту)</a>
-  form-login. Spring Security Taglib
-  Handler interceptor
-  Spring Exception Handling
-  Зміна локалі
-  Фільтрація JSON через @JsonView
-  Захист від XSS (Cross Site Scripting)
-  <a href="https://drive.google.com/open?id=0B9Ye2auQ_NsFZkpVM19QWFBOQ2c">Деплой в Heroku</a>
-  Локалізація datatables, помилок валідації
-  Обробка помилок 404 (NotFound)
-  Доступ до AuthorizedUser
-  <a href="https://drive.google.com/open?id=0B9Ye2auQ_NsFNUpzYW1nLUZTaXM">Співбесіда. Розробка ПЗ</a>
