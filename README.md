# FitTrack

FitTrack — вебзастосунок для обліку харчування, води, фізичної активності та ваги. Він складається з React PWA (клієнт), REST API на Spring Boot (сервер) і бази даних PostgreSQL. Застосунок можна встановити на смартфон як PWA і працювати з ним через браузер.

Проєкт виконано як курсову роботу. Окрема частина роботи — дослідження продуктивності аналітичного API та оптимізація підрахунку харчових підсумків (див. розділ [Оптимізація аналітики](#оптимізація-аналітики)).

## Можливості

- Реєстрація та вхід із JWT-автентифікацією; кожен користувач бачить лише власні записи.
- Каталог продуктів: пошук, пошук за штрихкодом, обрані продукти, історія пошуку.
- Щоденник харчування: калорії, білки, жири та вуглеводи рахуються з маси порції.
- Облік води, фізичної активності та ваги.
- Цілі користувача та розрахунок ІМТ, базового обміну (формула Міффліна — Сан Жеора) і добової норми калорій.
- Аналітика за період: щоденні підсумки та загальна статистика для графіків.

## Технології

| Частина | Стек |
|---|---|
| Сервер | Java 21, Spring Boot 4.1 (Web MVC, Security, Data JPA, Validation, Actuator), Lombok, JJWT 0.11.5 |
| База даних | PostgreSQL 15, міграції Flyway |
| Клієнт | React 19, React Router 7, Vite 7, vite-plugin-pwa, Recharts, @zxing/browser |
| Тестування | JUnit 5, Spring Boot Test, k6 (навантажувальні тести) |
| Збирання | Gradle (Kotlin DSL), Docker Compose для локальної БД |

## Структура репозиторію

```
FitTrack/
├── beckend/fittrack/                 # Spring Boot API
│   ├── src/main/java/.../fittrack/
│   │   ├── config/                   # SecurityConfig, ApplicationConfig
│   │   ├── security/                 # JwtService, JWT-фільтр
│   │   └── modules/
│   │       ├── user/                 # реєстрація, вхід, профіль
│   │       ├── producte/             # продукти, обрані, історія пошуку
│   │       ├── nutrition/            # їжа та вода
│   │       ├── activity/             # фізична активність
│   │       ├── weight/               # вага
│   │       ├── goals/                # цілі та розрахунки
│   │       └── analytics/            # аналітика за період
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/             # Flyway V1–V10
│   ├── performance/
│   │   ├── analytics-load.js         # k6-сценарій
│   │   └── results/                  # підсумки запусків k6 (JSON)
│   └── docker-compose.yml            # локальний PostgreSQL
└── frontend/FitTrack_PWA/            # React PWA (Vite)
```

## Запуск локально

### Потрібно встановити

- JDK 21
- Node.js 20 або новіший
- Docker (для PostgreSQL) або власний PostgreSQL

### 1. База даних

```bash
cd beckend/fittrack
docker compose up -d
```

Буде запущено PostgreSQL 15 на порту **5433** з базою `fittrack` (користувач `drack`, пароль `password`). Таблиці створюються автоматично міграціями Flyway під час першого запуску сервера.

### 2. Сервер

```bash
cd beckend/fittrack
./gradlew bootRun          # Windows: gradlew.bat bootRun
```

API буде доступне за адресою `http://localhost:8080`.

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

### 3. Клієнт

```bash
cd frontend/FitTrack_PWA
npm install
npm run dev
```

Vite запускається з `--host 0.0.0.0`, тому застосунок можна відкрити зі смартфона в тій самій мережі. Запити до `/api` проксуються на `http://localhost:8080`.

### Тести

```bash
cd beckend/fittrack
./gradlew test
```

## API

Усі маршрути, крім реєстрації, входу та читання каталогу продуктів, потребують заголовка `Authorization: Bearer <token>`.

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

Приклад:

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123"}' | jq -r .token)

curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8080/api/v1/analytics?startDate=2026-11-01&endDate=2026-11-07"
```

## База даних

Схема створюється міграціями Flyway (`V1`–`V10`): користувачі, продукти, обрані продукти, історія пошуку, цілі, записи їжі та води, активність, вага. Для кожної таблиці щоденних записів одразу створено складений індекс `(user_id, entry_date)`, бо більшість запитів має вигляд «записи користувача за дату або період».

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

## Відомі обмеження

- Секретний ключ JWT зараз записано в коді (`JwtService`). Для продакшену його треба перенести в змінну середовища.
- Дані для підключення до локальної БД у `application.yml` і `docker-compose.yml` призначені лише для розробки.
- Синхронізація з Apple Health або Mi Fitness не реалізована: активність вводиться вручну.

## Автор

Сенів Артем, група ФеІ-36с, Львівський національний університет імені Івана Франка, 2026.
