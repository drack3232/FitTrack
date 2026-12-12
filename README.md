# FitTrack

> *Кросплатформний вебзастосунок (PWA) для обліку харчування, води, фізичної активності та ваги.*

---

## Автор

- **ПІБ**: Сенів Артем
- **Група**: ФеІ-36с
- **Керівник**: Гера О. Б., доцент
- **Дата виконання**: [дд.мм.2026]

---

## Загальна інформація

- **Тип проєкту**: Вебзастосунок (PWA) з REST API
- **Мова програмування**: Java 21 (сервер), JavaScript (клієнт)
- **Фреймворки / Бібліотеки**: Spring Boot 4.1 (Web MVC, Security, Data JPA, Validation, Actuator), JJWT 0.11.5, Lombok, Flyway, React 19, React Router 7, Vite 7, vite-plugin-pwa, Recharts, @zxing/browser
- **База даних**: PostgreSQL 15
- **Тестування**: JUnit 5, Spring Boot Test, k6 (навантажувальні тести)

---

## Опис функціоналу

- Реєстрація та вхід із JWT-автентифікацією; кожен користувач бачить лише власні записи
- Каталог продуктів: пошук, пошук за штрихкодом, обрані продукти, історія пошуку
- Щоденник харчування: калорії, білки, жири та вуглеводи рахуються з маси порції
- Облік води,  фізичної активності та  ваги
- Цілі користувача, розрахунок ІМТ, базового обміну (формула Міффліна — Сан Жеора) і добової норми калорій
- Аналітика за період: щоденні підсумки та загальна статистика для графіків
- Встановлення на смартфон як PWA

---

## Опис основних класів / файлів

| Клас / Файл | Призначення |
|---|---|
| `FittrackApplication.java` | Точка входу серверної частини (Spring Boot) |
| `config/SecurityConfig.java` | Правила доступу до маршрутів, підключення JWT-фільтра |
| `security/JwtService.java` | Створення та перевірка JWT-токенів |
| `security/JwtAuthenticationFilter.java` | Читання токена із заголовка `Authorization` |
| `modules/user/controller/UserController.java` | Реєстрація, вхід, профіль користувача |
| `modules/producte/service/ProductService.java` | Каталог продуктів, пошук, пошук за штрихкодом |
| `modules/nutrition/service/FoodEntryService.java` | Записи щоденника харчування, розрахунок КБЖВ з маси порції |
| `modules/nutrition/repository/FoodEntryRepository.java` | Доступ до записів їжі, агрегатний запит `findDailyNutritionAggregates` |
| `modules/goals/service/CalorieCalculationService.java` | Розрахунок ІМТ, базового обміну та добової норми калорій |
| `modules/analytics/service/AnalyticsService.java` | Щоденні підсумки та статистика за період |
| `src/main/resources/db/migration/` | Міграції Flyway `V1`–`V10` (схема БД) |
| `performance/analytics-load.js` | k6-сценарій навантажувального тесту |
| `frontend/FitTrack_PWA/src/main.jsx` | Точка входу клієнта |
| `frontend/FitTrack_PWA/src/App.jsx` | Маршрути інтерфейсу (React Router) |
| `frontend/FitTrack_PWA/src/lib/api.js` | Запити до REST API |
| `frontend/FitTrack_PWA/src/components/BarcodeScanner.jsx` | Сканування штрихкоду камерою |

---

## Як запустити проєкт "з нуля"

### 1. Встановлення інструментів

- JDK 21
- Node.js 20 або новіший + npm
- Docker (для PostgreSQL) або власний PostgreSQL 15

### 2. Клонування репозиторію

```bash
git clone https://github.com/drack3232/FitTrack.git
cd FitTrack
```

### 3. Встановлення залежностей

```bash
# Backend: залежності Gradle завантажуються автоматично під час першого запуску

# Frontend
cd frontend/FitTrack_PWA
npm install
```

### 4. Налаштування

#### База даних

```bash
cd beckend/fittrack
docker compose up -d
```

Буде запущено PostgreSQL 15 на порту **5433** з базою `fittrack` (користувач `drack`, пароль `password`). Таблиці створюються автоматично міграціями Flyway під час першого запуску сервера.

#### Сервер

Налаштування підключення знаходяться в `src/main/resources/application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5433/fittrack
    username: drack
    password: password
  jpa:
    hibernate:
      ddl-auto: validate   # схему змінює лише Flyway
    show-sql: true
  flyway:
    enabled: true
    baseline-on-migrate: true
```


### 5. Запуск

```bash
# Backend
cd beckend/fittrack
./gradlew bootRun          # Windows: gradlew.bat bootRun

# Frontend
cd frontend/FitTrack_PWA
npm run dev
```

API буде доступне за адресою `http://localhost:8080`. Vite запускається з `--host 0.0.0.0`, тому застосунок можна відкрити зі смартфона в тій самій мережі. Запити до `/api` проксуються на `http://localhost:8080`.

### 6. Тести

```bash
cd beckend/fittrack
./gradlew test
```

---

## API приклади

Усі маршрути, крім реєстрації, входу та читання каталогу продуктів, потребують заголовка `Authorization: Bearer <token>`.

### Авторизація

**POST /api/v1/users/register**

```json
{
  "email": "user@example.com",
  "password": "secret123",
  "gender": "MALE",
  "age": 20,
  "weight": 70.0,
  "height": 178.0
}
```

**POST /api/v1/users/login**

```json
{
  "email": "user@example.com",
  "password": "secret123"
}
```

**Response:**

```json
{
  "token": "jwt_token_here"
}
```

### Харчування

**POST /api/v1/nutrition/foods**

```json
{
  "productId": 1,
  "mealType": "BREAKFAST",
  "entryDate": "2026-11-01",
  "quantityGrams": 150
}
```

`mealType`: `BREAKFAST`, `LUNCH`, `DINNER`, `SNACK`.

### Аналітика

**GET /api/v1/analytics?startDate=2026-11-01&endDate=2026-11-07**

Повертає щоденні підсумки харчування, води, активності та ваги за період.

### Усі модулі

| Модуль | Базовий шлях | Основні операції |
|---|---|---|
| Користувачі | `/api/v1/users` | `POST /register`, `POST /login`, `GET /me` |
| Продукти | `/api/v1/products` | CRUD, `GET /search`, `GET /barcode/{barcode}`, обрані (`/{id}/favorite`, `/favorites`) |
| Історія пошуку | `/api/v1/products/search-history` | додати, переглянути, видалити |
| Харчування | `/api/v1/nutrition/foods` | CRUD записів їжі |
| Вода | `/api/v1/nutrition/water` | CRUD, `GET /total` |
| Підсумок дня | `/api/v1/nutrition/summary` | калорії та БЖВ за день |
| Активність | `/api/v1/activities` | CRUD, `GET /summary` |
| Вага | `/api/v1/weights` | CRUD, `GET /period`, `GET /progress` |
| Цілі | `/api/v1/goals` | `GET/PUT /me`, `GET /me/calculations` |
| Аналітика | `/api/v1/analytics` | `GET ?startDate=YYYY-MM-DD&endDate=YYYY-MM-DD` |

---

## Інструкція для користувача

1. **Сторінка входу** (`/login`) — вхід в існуючий обліковий запис або реєстрація нового.

2. **Після входу** в боковому меню доступні розділи:
   - `Огляд` — панель із підсумками дня
   - `Аналітика` — графіки за вибраний період
   - `Харчування` — додавання їжі до щоденника за прийомами їжі
   - `Вода` — облік випитої води
   - `Активність` — запис тренувань
   - `Моя вага` — історія та прогрес ваги
   - `Продукти` — каталог, пошук, сканування штрихкоду, обрані продукти
   - `Мої цілі` — ціль, рівень активності, розрахунок норми калорій
   - `Профіль` — дані користувача

3. **Встановлення на смартфон**: відкрити застосунок у браузері та додати його на головний екран (PWA).

---

## Приклади / скриншоти

![Панель огляду](docs/screenshots/dashboard.png)

![Каталог продуктів](docs/screenshots/products.png)

![Щоденник харчування](docs/screenshots/nutrition.png)

![Аналітика](docs/screenshots/analytics.png)

![Вигляд на смартфоні](docs/screenshots/mobile.png)

---

## Проблеми і рішення

| Проблема | Рішення |
|---|---|
| Gradle Wrapper не завантажує дистрибутив (мережевий тайм-аут) | Збільшити `networkTimeout` у `gradle-wrapper.properties` і повторити збірку |
| SnakeYAML: expected «:» під час читання `application.yml` | Прибрати сторонні рядки з YAML і відновити правильний синтаксис |
| Драйвер PostgreSQL отримує буквальний рядок `${SPRING_DATASOURCE_URL}` | Налаштувати змінні середовища (Variables у Railway) з посиланням на сервіс Postgres і додати `JWT_SECRET` |
| Прямий перехід на `/login` повертає 404 від Spring Boot | Повертати `index.html` для маршрутів інтерфейсу, зберігши правила авторизації для `/api/**` |
| Аналітика за період працює повільно на великій кількості записів | Перенести підрахунок харчових підсумків у PostgreSQL (див. нижче) |

---

## Оптимізація аналітики

Ендпоінт `GET /api/v1/analytics` повертає щоденні підсумки харчування, води, активності та ваги за період. На великій кількості записів він працював повільно, тому підрахунок харчових підсумків перенесли з Java в PostgreSQL (коміт `4a6c6f1`).

| | До (коміт `5a48e86`) | Після (коміт `4a6c6f1`) |
|---|---|---|
| Метод репозиторію | `findByUser_IdAndEntryDateBetween…` повертає `List<FoodEntry>` | `findDailyNutritionAggregates` (`@Query`, JPQL) |
| SQL | `SELECT` усіх стовпців + `ORDER BY` | `SELECT entry_date, SUM(...)` + `GROUP BY entry_date` |
| Де рахуються суми | Java Streams, 4 проходи по записах дня | PostgreSQL |
| Рядків з БД до Java (100 000 записів, 7 днів) | 100 000 | 7 |
| Об'єкти в JVM | 100 000 сутностей `FoodEntry` | 7 проєкцій `FoodDailyAggregate` |
| Схема БД та індекси | — | без змін |
| Контракт API | — | без змін |

Новий запит:

```java
@Query("""
    SELECT f.entryDate AS entryDate,
           SUM(f.calories) AS caloriesConsumed,
           SUM(f.proteinGrams) AS proteinGrams,
           SUM(f.fatGrams) AS fatGrams,
           SUM(f.carbGrams) AS carbsGrams
    FROM FoodEntry f
    WHERE f.user.id = :userId
      AND f.entryDate BETWEEN :startDate AND :endDate
    GROUP BY f.entryDate
    ORDER BY f.entryDate
    """)
List<FoodDailyAggregate> findDailyNutritionAggregates(
        @Param("userId") Long userId,
        @Param("startDate") LocalDate startDate,
        @Param("endDate") LocalDate endDate);
```

### Результати (k6, 100 000 записів, 100 запитів, 2 VU)

| Показник | До | Після | Зміна |
|---|---|---|---|
| Середній час, мс | 714,61 | 29,44 | у 24,3 раза менше |
| p95, мс | 857,77 | 48,95 | у 17,5 раза менше |
| Пропускна здатність, запитів/с | 2,78 | 67,39 | у 24,2 раза більше |

`EXPLAIN ANALYZE` для нового запиту: виконання 23,7 мс, 7 рядків результату, Parallel Seq Scan по `food_entries`. Індекс `(user_id, entry_date)` тут не використовується, бо всі тестові записи належать одному користувачу і потрапляють у запитаний тиждень. Правильність перевірено контрольними сумами калорій, білків, жирів і вуглеводів.

### Середовище

Навантажувальні тести виконувалися локально на ноутбуці Redmi Book 16 Pro 2024. Серверна частина FitTrack і k6 запускалися на цьому самому пристрої, запити надсилалися на `http://localhost:8080`. Отримані значення часу відповіді й пропускної здатності стосуються саме цього середовища.

### Як повторити тест

Потрібно встановити [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/).

```bash
cd beckend/fittrack
k6 run \
  -e BASE_URL=http://localhost:8080 \
  -e TOKEN=<jwt> \
  -e REQUESTS=100 \
  -e VUS=2 \
  --summary-export performance/results/my-run.json \
  performance/analytics-load.js
```

Сценарій звертається до `/api/v1/analytics?startDate=2026-11-01&endDate=2026-11-07` і перевіряє, що частка помилок менша за 1 %. Результати попередніх запусків лежать у `performance/results/`.

---

## Відомі обмеження

- Секретний ключ JWT зараз записано в коді (`JwtService`). Для продакшену його треба перенести в змінну середовища.
- Дані для підключення до локальної БД у `application.yml` і `docker-compose.yml` призначені лише для розробки.
- Синхронізація з Apple Health або Mi Fitness не реалізована: активність вводиться вручну.

---

## Використані джерела / література

- Mifflin M. D. et al. A new predictive equation for resting energy expenditure in healthy individuals. Am. J. Clin. Nutr. 1990
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/data/sql.html)
- [Spring Security Documentation](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [React Documentation](https://react.dev/)
- [MDN Web Docs. Progressive web apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- [PostgreSQL Documentation. Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Flyway Documentation](https://documentation.red-gate.com/flyway)
- [JWT (RFC 7519)](https://www.rfc-editor.org/rfc/rfc7519.html)
- [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/)
- [Docker Documentation. Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
