# Схема бази даних: сервіс таксі


СУБД: PostgreSQL 16. Усі первинні ключі: `BIGINT GENERATED ALWAYS AS IDENTITY`
(крім `drivers`, де ключ збігається з `users.id`). Гроші: `NUMERIC(10,2)`. Час: `TIMESTAMPTZ`.
Статуси: `VARCHAR` + `CHECK` (простіше мігрувати, ніж `ENUM`).


## Опис таблиць

### Таблиця: `users`

Призначення: облікові записи всіх людей у системі (пасажири та водії). Підтримує soft delete.

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор користувача |
| email | VARCHAR(255) | UNIQUE, NOT NULL, CHECK (email LIKE '%_@_%') | Електронна пошта |
| phone | VARCHAR(20) | UNIQUE, NOT NULL, CHECK (phone ~ '^\+?[0-9]{10,15}$') | Телефон |
| full_name | VARCHAR(150) | NOT NULL | Ім'я та прізвище |
| password_hash | VARCHAR(255) | NOT NULL | Хеш пароля |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Час реєстрації |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Час останньої зміни |
| deleted_at | TIMESTAMPTZ | NULL | Мітка soft delete |

Індекси:
- `uq_users_email`, `uq_users_phone` (автоматично через UNIQUE; використовуються при вході)
- `idx_users_active` на `id` `WHERE deleted_at IS NULL` (частковий, для вибірок активних)

Зв'язки:
- 1:0..1 з `drivers`
- 1:N з `rides` (як пасажир)

### Таблиця: `drivers`

Призначення: профіль водія. Кожен водій є користувачем, окремої таблиці пасажирів немає: пасажиром може бути будь-який користувач.

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| user_id | BIGINT | PRIMARY KEY, FK → users(id) ON DELETE RESTRICT | Збігається з id користувача |
| license_number | VARCHAR(30) | UNIQUE, NOT NULL | Номер посвідчення |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'offline', CHECK IN ('offline','available','on_trip') | Поточний статус |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Дата реєстрації як водія |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Остання зміна |

Індекси:
- `idx_drivers_available` на `user_id` `WHERE status = 'available'` (частковий, для пошуку вільних водіїв)

Зв'язки:
- 1:N з `vehicles`

### Таблиця: `tariffs`

Призначення: класи обслуговування та їх ціни (economy, comfort, business).

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор тарифу |
| name | VARCHAR(50) | UNIQUE, NOT NULL | Назва класу |
| base_fare | NUMERIC(8,2) | NOT NULL, CHECK (>= 0) | Вартість подачі |
| price_per_km | NUMERIC(8,2) | NOT NULL, CHECK (>= 0) | Ціна за кілометр |
| price_per_min | NUMERIC(8,2) | NOT NULL, CHECK (>= 0) | Ціна за хвилину |
| min_fare | NUMERIC(8,2) | NOT NULL, CHECK (>= 0) | Мінімальна вартість поїздки |
| is_active | BOOLEAN | NOT NULL, DEFAULT true | Чи доступний для замовлення |

Зв'язки: 1:N з `vehicles` та `rides`.

### Таблиця: `vehicles`

Призначення: автомобілі водіїв.

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор авто |
| driver_id | BIGINT | NOT NULL, FK - drivers(user_id) ON DELETE RESTRICT | Власник |
| tariff_id | BIGINT | NOT NULL, FK - tariffs(id) ON DELETE RESTRICT | Клас авто |
| plate_number | VARCHAR(15) | UNIQUE, NOT NULL | Державний номер |
| make | VARCHAR(50) | NOT NULL | Марка |
| model | VARCHAR(50) | NOT NULL | Модель |
| manufacture_year | SMALLINT | NOT NULL, CHECK BETWEEN 1990 AND 2100 | Рік випуску |
| seats | SMALLINT | NOT NULL, CHECK BETWEEN 1 AND 8 | Пасажирські місця |
| is_active | BOOLEAN | NOT NULL, DEFAULT true | Чи використовується зараз |

Індекси:
- `uq_vehicles_active_driver` UNIQUE на `driver_id` `WHERE is_active` (в одного водія лише одне активне авто)
- `idx_vehicles_tariff` на `tariff_id`

### Таблиця: `promo_codes`

Призначення: промокоди зі знижкою у відсотках.

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор |
| code | VARCHAR(30) | UNIQUE, NOT NULL | Код |
| discount_percent | SMALLINT | NOT NULL, CHECK BETWEEN 1 AND 100 | Розмір знижки |
| valid_from | TIMESTAMPTZ | NOT NULL | Початок дії |
| valid_to | TIMESTAMPTZ | NOT NULL, CHECK (valid_to > valid_from) | Кінець дії |
| max_uses | INTEGER | NULL, CHECK (max_uses > 0) | Ліміт використань (NULL: без ліміту) |
| is_active | BOOLEAN | NOT NULL, DEFAULT true | Чи активний |

Кількість використань не зберігається: вона обчислюється з `rides`, щоб не дублювати дані.

### Таблиця: `rides`

Призначення: центральна таблиця: поїздки та їх поточний стан.

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор поїздки |
| passenger_id | BIGINT | NOT NULL, FK - users(id) ON DELETE RESTRICT | Пасажир |
| vehicle_id | BIGINT | NULL, FK - vehicles(id) ON DELETE RESTRICT | Авто (NULL, доки водія не призначено) |
| tariff_id | BIGINT | NOT NULL, FK - tariffs(id) ON DELETE RESTRICT | Обраний клас |
| promo_code_id | BIGINT | NULL, FK - promo_codes(id) ON DELETE SET NULL | Застосований промокод |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'requested' | requested, accepted, in_progress, completed, cancelled |
| pickup_address | VARCHAR(255) | NOT NULL | Адреса подачі |
| pickup_lat / pickup_lng | NUMERIC(9,6) | NOT NULL | Координати подачі |
| dropoff_address | VARCHAR(255) | NOT NULL | Адреса призначення |
| dropoff_lat / dropoff_lng | NUMERIC(9,6) | NOT NULL | Координати призначення |
| distance_km | NUMERIC(6,2) | NOT NULL, CHECK (> 0) | Орієнтовна відстань |
| duration_min | INTEGER | NOT NULL, CHECK (> 0) | Орієнтовна тривалість |
| estimated_price | NUMERIC(10,2) | NOT NULL, CHECK (>= 0) | Ціна на момент замовлення |
| final_price | NUMERIC(10,2) | NULL, CHECK (>= 0) | Підсумкова ціна |
| requested_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Час замовлення |
| accepted_at / started_at / completed_at / cancelled_at | TIMESTAMPTZ | NULL | Часові мітки етапів |
| version | INTEGER | NOT NULL, DEFAULT 1 | Лічильник для оптимістичного блокування |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Остання зміна |

CHECK-обмеження (окрім перелічених у стовпцях):
- `chk_rides_status`: статус належить дозволеному переліку
- `chk_rides_coords`: широта в [-90, 90], довгота в [-180, 180]
- `chk_rides_vehicle_by_status`: для `requested` авто відсутнє, для `accepted`, `in_progress`, `completed` обов'язкове
- `chk_rides_final_price`: `final_price` заповнена тоді й лише тоді, коли статус `completed`
- `chk_rides_time_order`: `started_at >= accepted_at`, `completed_at >= started_at`

Індекси:
- `idx_rides_passenger_requested` на `(passenger_id, requested_at DESC)`: історія пасажира
- `idx_rides_vehicle_status` на `(vehicle_id, status)`: поїздки авто та водія
- `idx_rides_pending` на `requested_at` `WHERE status = 'requested'`: черга замовлень без водія
- `idx_rides_completed_at` на `completed_at` `WHERE status = 'completed'`: аналітика за періодами
- `uq_rides_active_passenger` UNIQUE на `passenger_id` `WHERE status IN ('requested','accepted','in_progress')`: не більше однієї активної поїздки в пасажира
- `uq_rides_active_vehicle` UNIQUE на `vehicle_id` `WHERE status IN ('accepted','in_progress')`: авто не може виконувати дві поїздки одночасно

### Таблиця: `payments`

Призначення: оплата поїздки (одна оплата на поїздку).

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор оплати |
| ride_id | BIGINT | UNIQUE, NOT NULL, FK → rides(id) ON DELETE RESTRICT | Поїздка |
| amount | NUMERIC(10,2) | NOT NULL, CHECK (>= 0) | Сума |
| method | VARCHAR(10) | NOT NULL, CHECK IN ('card','cash') | Спосіб оплати |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'pending', CHECK IN ('pending','paid','failed','refunded') | Статус |
| paid_at | TIMESTAMPTZ | NULL | Час оплати |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Час створення запису |

CHECK: `status <> 'paid' OR paid_at IS NOT NULL`.

`ON DELETE RESTRICT` навмисний: фінансові записи не можна видалити каскадом разом із поїздкою.

### Таблиця: `reviews`

Призначення: оцінка поїздки пасажиром (оцінюється водій). Автор відгуку збігається з `rides.passenger_id`, тому окремо не зберігається.

| Стовпець | Тип | Обмеження | Опис |
|----------|-----|-----------|------|
| id | BIGINT | PRIMARY KEY, IDENTITY | Ідентифікатор відгуку |
| ride_id | BIGINT | UNIQUE, NOT NULL, FK - rides(id) ON DELETE CASCADE | Поїздка |
| rating | SMALLINT | NOT NULL, CHECK BETWEEN 1 AND 5 | Оцінка |
| comment | TEXT | NULL | Коментар |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | Час відгуку |

## Рішення щодо дизайну

### Чому така структура

- **Один `users` для всіх.** Окремі `passengers` і `drivers` з дублюванням контактів порушили б DRY, а одна таблиця з полем `role` залишила б у рядках пасажирів порожні поля водія. Тому: база `users` і розширення `drivers` за ключем `user_id`.

### Нормалізація (3НФ)

- **1НФ:** усі значення атомарні, повторюваних груп немає.
- **2НФ:** усі таблиці мають простий (одностовпцевий) первинний ключ, тому часткових залежностей немає.
- **3НФ:** транзитивних залежностей немає. Зокрема, у `rides` немає `driver_id`: водій визначається через `vehicle_id - vehicles.driver_id`. Середній рейтинг водія не зберігається, його обчислює запит із `reviews`.

### Свідомі компроміси

- Окремого журналу змін статусу немає: моменти переходів зберігаються в часових мітках `rides` (`accepted_at`, `started_at`, `completed_at`, `cancelled_at`). Цього достатньо для аналітики часу очікування та відсотка скасувань, але повної історії переходів і інформації про те, хто їх виконав, система не веде.
- `rides.status` частково виводиться з часових міток, але зберігається окремо для індексів і простих вибірок. Узгодженість забезпечується CHECK-обмеженнями та сервісним шаром, який змінює статус і мітку в одній транзакції.
- `estimated_price` і `final_price` зберігаються як «знімок»: тарифи згодом можуть змінитися, а ціна конкретної поїздки має залишитися.
- Адреси зберігаються текстом у `rides`, без довідника адрес і без PostGIS: це спрощує проєкт, а відстань рахується за формулою гаверсинуса.
- `UNIQUE` на `users.email` діє і для видалених акаунтів (soft delete), щоб не повторно використовувати чужу електронну пошту.

### Стратегія індексування

- Індекси під запити: історія пасажира, черга замовлень, пошук вільних водіїв, аналітика за період.
- Частковий індекс економить місце, коли запит торкається невеликої частки рядків (`status = 'requested'`, `status = 'available'`).
- Часткові UNIQUE-індекси реалізують бізнес-правила на рівні БД (одна активна поїздка на пасажира, одне активне авто на водія). Це надійніше за перевірку лише в коді, бо захищає від гонок.

## Автомат статусів поїздки

requested -> accepted -> in_progress -> completed
    v            v  
cancelled    <----

Інші переходи заборонені й відхиляються сервісним шаром.


