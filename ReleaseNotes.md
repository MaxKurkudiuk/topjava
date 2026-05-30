# TopJava Release Notes
### Topjava 13
- [Міграція на Bootstrap 4](https://getbootstrap.com/docs/4.1/migration/)
- Додав [Responsive behaviors](https://getbootstrap.com/docs/4.1/components/navbar/#responsive-behaviors) - при зменшенні ширини екрану навігація згортається в кнопку
- Для відображення кольору їжі і вимкненого юзера використовую [data-* атрибути](https://developer.mozilla.org/ru/docs/Web/Guide/HTML/Using_data_attributes)
- В `inputField.tag` передаю як параметр код для локалізації label, а в `i18n.jsp` передаю як параметр `page`. Див. [JSP include action with parameter example](https://beginnersbook.com/2013/12/jsp-include-with-parameter-example)

### Topjava 12
- оновив версії: Spring 5.x, Spring Data 2.x, Ehcache 3.x, datatables, datetimepicker
- додав відео рішень HW0 з одним проходом
- виправив відео [Огляд Spring Framework. Spring Context](https://drive.google.com/file/d/1fBSLGEbc7YXBbmr_EwEHltCWNW_pUmIH). Дописав про Constructor injection.
- замінив відео про тестування сервісів. Замість саморобних матчерів почали використовувати [AssertJ](http://joel-costigliola.github.io/assertj/index.html). Відео [Тестування UserService через AssertJ](https://drive.google.com/open?id=1SPMkWMYPvpk9i0TA7ioa-9Sn1EGBtClD), тривалість 1:53
- зробив [відео з jQuery конвертерами і дефолтними групами валідації при збереженні в базу](https://drive.google.com/open?id=1tOMOdmaP5OQ7iynwC77bdXSs-13Ommax)
- зробив [відео з новим `DelegatingPasswordEncoder` і Json READ/WRITE access](https://drive.google.com/file/d/1XZXvOThinzPw4EhigAUdo8-MWT_g8wOt/view?usp=sharing)
- прибрав `AccessType.PROPERTY` для `AbstractBaseEntity.id` (див. [fixed HHH-3718](https://hibernate.atlassian.net/browse/HHH-3718))
- видалив `PasswordUtil`, повертаю статус `NO_CONTENT` для REST delete, прибрав групи валідації в `UserTo`
- замінив у jQuery [success на done](https://stackoverflow.com/a/22213543/548473)
- замість `lang.jsp` зробив загальний `bodyHeader.jsp`

### Topjava 11
- додав
  - доп. рішення HW1 через один return та O(N)
  - розфарбував лог ([Logback layouts coloring](https://logback.qos.ch/manual/layouts.html#coloring))
- рефакторинг
  - полагодив commit форми по cancel (`history.back()`) в FireFox
  - замінив не робочий DependencyCi на [VersionEye](https://www.versioneye.com/) з перевіркою залежностей на uptodate
  - полагодив `CrudUserRepository.getWithMeals()` через `@EntityGraph`. З кількома ролями (у адміна) їжа дублюється
  - полагодив тести контролерів з профілем JDBC (`JpaUtil` відсутній в контексті JDBC)
  - перейменував `meal.jsp/user.jsp` в `mealForm.jsp/userForm.jsp`
  - в `InMemoryMealRepositoryImpl.save()` зробив update атомарним
  - перейменував методи сервісів `save` в `create`
  - перейменував і зробив класи `BaseEntity` і `NamedEntity` абстрактними
  - оновив Noty і API з ним до 3.1.0. Додав glyphicon в повідомлення Noty
  - замінив `MATCHER_WITH_EXCEED` на валідацію через [JSONassert](https://github.com/skyscreamer/JSONassert).
  - замінив застарілі валідатори `org.hibernate.validator.constraints` на `javax.validation.constraints`
  - прибрав пароль з результатів REST через [@JsonProperty READ_ONLY / WRITE_ONLY](https://stackoverflow.com/questions/12505141/only-using-jsonignore-during-serialization-but-not-deserialization/12505165#12505165). Тести на REST довелося виправити додаванням в JSON пароля як додаткового параметра (`JsonUtil.writeWithExtraProps`)
  - **прибрав JSON View і зробив перетворення часу на UI за допомогою [jQuery converters](http://api.jquery.com/jQuery.ajax/#using-converters)**
  - **змінив [групу валідації за замовчуванням при збереженні через JPA](https://stackoverflow.com/questions/16930623/16930663#16930663).** Тепер 
  всі валідатори в моделі працюють за замовчуванням (`groups` не потрібні).
  - Додав в `ErrorInfo` тип помилки `ErrorType` + i18n.
  
- правки
  - перейменував `ModelMatcher` в `BeanMatcher` і полагодив: можна порівнювати тільки впорядковані колекції (List)
  - змінив залежність `org.hibernate:hibernate-validator`  на `org.hibernate.validator:hibernate-validator` (warning при збірці)
  
### Topjava 10
- додав
  -  доступ до AuthorizedUser через [`@AuthenticationPrincipal`](http://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#mvc-authentication-principal) і [authentication Tag](http://docs.spring.io/spring-security/site/docs/current/reference/html/taglibs.html#the-authentication-tag)
  - [Обробку 404 NotFound](https://stackoverflow.com/questions/18322279/spring-mvc-spring-security-and-error-handling)
  - локалізацію помилок валідації
  - перевірки json у тестах через [JSONassert](https://github.com/skyscreamer/JSONassert) і [через jsonPath](https://www.petrikainulainen.net/programming/spring-framework/integration-testing-of-spring-mvc-applications-write-clean-assertions-with-jsonpath/)
  - [логування від Postgres Driver](http://stackoverflow.com/a/43242620/548473)
  - в `.travis.yml` [збірку лише гілки master](https://docs.travis-ci.com/user/customizing-the-build#Building-Specific-Branches)
  - [захист від кешування ajax запитів в IE](https://stackoverflow.com/a/4303862/548473)
  - обробку заборони модифікації системних юзерів через універсальний `ApplicationException`
 - рефакторинг
   - зробив `@EntityGraph` через `attributePaths`
   - реализаовал обработку дублирования `user.email` и `meal.dateTime` через [Controller Based Exception Handling](https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc#controller-based-exception-handling)
   - змінив відключення транзакційності в тестах через `@Transactional(propagation = Propagation.NEVER)`
   - зробив вибір у сервлеті через switch
   - [усе логування зробив через {} форматування](http://stackoverflow.com/questions/10555409/logger-slf4j-advantages-of-formatting-with-instead-of-string-concatenation) і виправив його в контролерах (поле перевірки id)
   - [перейшов на конструктор DI](http://stackoverflow.com/questions/39890849/what-exactly-is-field-injection-and-how-to-avoid-it)
   - в `ModelMatcher` перейменував `Comparator` -> `Equality`
   - [заінлайнив усі лямбди](http://stackoverflow.com/questions/19718353/is-repeatedly-instantiating-an-anonymous-class-wasteful) (компаратори, ModelMatcher.equality)
   - змінилася реалізація `JdbcUserRepositoryImpl.getAll()`
   - на UI кнопки в таблиці замінилися на лінки, виправив повідомлення локалізації
   - [зробив кастомізацію JSON (@JsonView) і валідацію (groups)](https://drive.google.com/file/d/0B9Ye2auQ_NsFRTFsTjVHR2dXczA) для даних їжі, що віддаються на UI
   - в `JdbcUserRepositoryImpl` змінив `MapSqlParameterSource` на `BeanPropertySqlParameterSource`
- видалив   
  - залежність `javax.transaction.jta` (вже не потрібна)
  -  `${spring.version}` у `pom.xml` залежностях (вже є в `spring-framework-bom`)
  - distinct із запиту Hibernate на користувачів з ролями. [Оптимізація запиту distinct: 15.16.2](https://docs.jboss.org/hibernate/orm/5.2/userguide/html_single/Hibernate_User_Guide.html#hql-distinct) 
  - зайві `<div>` теги (`shadow` і `view-box`)

### Topjava 9
- додав
  - вибір профілю бази через `ActiveProfilesResolver`/`AllActiveProfileResolver` на основі драйвера бази в classpath
  - відео <a href="https://drive.google.com/file/d/0B9Ye2auQ_NsFVmdpNDJSNXRTWUE">Cascade. Auto generate DDL.</a>
  - перевірку на правильність id в Ajax/Rest контролерах (<a href="http://stackoverflow.com/a/32728226/548473">treat IDs in REST body</a>)
  - тести на валідацію вхідних значень контролерів і <a href="http://hibernate.org/validator/documentation/getting-started/#unified-expression-language-el">залежність на імплементацію</a>
  - <a href="http://getbootstrap.com/components/#glyphicons">Bootstrap Glyphicons</a>
- рефакторинг
  - перейменував `TimeUtil` в `DateTimeUtil`
  - перейменував `ExceptionUtil` в `ValidationUtil`
  - замінив валідацію <a href="http://stackoverflow.com/questions/17137307">`@NotEmpty` на `@NotBlank`</a>
  - замінив `CascadeType.REMOVE` на <a href="http://stackoverflow.com/questions/21149660">`@OnDelete`</a>
  - змінив `JdbcUserRepositoryImpl.getAll()`
  - оновив jQuery до 3.x, виключив з залежностей webjars непотрібні jQuery
  - зробив <a href="http://stackoverflow.com/questions/436411/where-should-i-put-script-tags-in-html-markup/24070373#24070373">завантаження скриптів асинхронним</a>
  - фільтр їжі зробив у [Bootstrap Panels](http://getbootstrap.com/components/#panels)
  - замість `Persistable` ввів інтерфейс `HasId` і успадковую від нього як Entity, так і TO
  - зробив універсальну обробку виключень дублювання email і dateTime

### Topjava 8
- додав:
  - [захист від XSS (Cross-Site Scripting)](http://stackoverflow.com/a/40644276/548473)
  - інтеграцію з <a href="https://dependencyci.com/">Dependency Ci</a> і <a href="https://travis-ci.org/">Travis Ci</a> 
  - локалізацію календаря
  - зведення за результатами тестів
  - приклади запитів curl у `config/curl.md`
  - <a href="https://datatables.net/examples/styling/bootstrap.html">DataTables/Bootstrap 3 integration</a>
  - тести на профіль деплою Heroku (загальна кількість JUnit тестів стала 102)
- видалил залежність `jul-to-slf4j`
- рефакторинг
  - перейменував усі класи `UserMeal**` в `Meal**`, JSP
  - перейменував `LoggedUser` в `AuthorizedUser`
  - полагодив роботу з PK Hibernate у випадку ледачого завантаження (баг <a href="https://hibernate.atlassian.net/browse/HHH-3718">HHH-3718</a>)
  - змінив у `BaseEntity` `equals/hashCode/implements Persistable`
  - в `InMemoryMealRepositoryImpl` виділив метод `getAllStream` 
  - переніс перевірки передумов `Assert` із `InMemory` репозиторіїв у сервіси
  - перейменував класи _Proxy*_ на більш адекватні _Crud*_
  - змінив реалізацію `JpaMealRepositoryImpl.get`, додав у JPA модель `@BatchSize`
  - замість `@RequestMapping` ввів Spring 4.3 анотації `@Get/Post/...Mapping`
  - змінив авторизацію в тестах не-REST контролерів
  - переніс виклики `UserUtil.prepareToSave` із `AbstractUserController` у `UserServiceImpl`
  - зарефакторив обробку помилок (`ExceptionInfoHandler`)

### Topjava 7
- додав:
  - [JPA 2.1 EntityGraph](https://docs.oracle.com/javaee/7/tutorial/persistence-entitygraphs002.htm)
  - [Jackson @JsonView](https://habrahabr.ru/post/307392/)
  - валідацію об’єктів REST
  - [i18n в JavaScript](http://stackoverflow.com/a/6242840/548473)
  - перевірку передумов і відео <a href="https://drive.google.com/open?id=0B9Ye2auQ_NsFU005ZzBNZmZnTVU">Методы улучшения качества кода</a>
  - інтеграцію з <a href="https://www.codacy.com/">перевіркою коду в Codacy</a>
  - [порівняння часу виконання запитів при різних meals індексах](https://drive.google.com/open?id=0B9Ye2auQ_NsFX3RLcnJCWmQ2Y0U)
- tomcat7-maven-plugin плагін переключили на Tomcat 8 (cargo-maven2-plugin)
- рефакторинг 
  - обробку помилок зробив з array
  - матчери тестування (зробив автоматичні обгортки і порівняння на основі переданого компаратора)
  - виніс форматування дати в `functions.tld`

### Topjava 3-6
- додав
  - [випускний проєкт](https://drive.google.com/open?id=0B9Ye2auQ_NsFcG83dEVDVTVMamc)
  - у таблицю meals складений індекс 
  - константи `Profiles.ACTIVE_DB`, `Profiles.DB_IMPLEMENTATION`
  - перевірки і тести на `NotFound` для `UserMealService.getWithUser` і  `UserService.getWithMeals`
  - у MockMvc фільтр CharacterEncodingFilter
  - захист від міжсайтової підробки запиту, відео <a href="https://drive.google.com/open?id=0B9Ye2auQ_NsFNDlPZGdUNThzNUU">Межсайтовая подделка запроса (CSRF)</a>
  - обмеження на діапазон дат для фільтра їжі
- рефакторинг
  - UserMealsUtil, ProfileRestController, компараторів у репозиторії 
  - `LoggedUser` успадкував від `org.springframework.security.core.userdetails.User`
  - перейменував `DbTest` в `AbstractServiceTest` і переніс сюди `@ActiveProfiles`
  - зробив виконання скриптів у тестах через анотацію `@Sql`
  - замість використання id і селектора зробив обробник `onclick`
  - змінив формат введення дати у формі без 'T'
- прибрав
  - `LoggerWrapper`
  - <a href="http://dandelion.github.io">Dandelion обгортку к datatables</a>
- оновив 
  - Hibernate до 5.x і Hibernate Validator, додалися нові залежності і `jackson-datatype-hibernate5`
  - datatables API (1.10)
  - Postgres драйвер. Новий драйвер підтримує Java 8 Time API, розділив реалізацію JdbcMealRepositoryImpl на Java8 (Postgresql) і Timestamp (HSQL)
