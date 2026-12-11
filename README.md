# Навчальний проєкт «Нова пошта»

**Дисципліна:** Архітектура програмного забезпечення

**Автор:** Рудяк Богдан Миколайович

**Заклад освіти:** IT STEP University, магістратура «Комп'ютерні науки»

## Про проєкт

Репозиторій містить архітектурну документацію навчальної системи доставки відправлень, створеної за прикладом служби «Нова пошта». Система дозволяє клієнтам оформлювати й оплачувати відправлення та відстежувати посилки. Персонал через неї приймає, сортує та видає посилки, кур'єри виконують доставку, а бізнес-клієнти інтегрують свої CRM та інтернет-магазини через API.

Запропонована архітектура складається з вебзастосунку (React / TypeScript), мобільного застосунку (iOS / Android), одного Backend API (Node.js / REST), бази даних PostgreSQL та окремого Notification Worker для надійного надсилання сповіщень.

## Навігація

| Завдання | Зміст | Документ |
|---|---|---|
| ДЗ-1 | Актори, обмеження, unhappy paths, функціональні та нефункціональні вимоги | [requirements.md](docs/homework-1/requirements.md) |
| ДЗ-2 | C4-модель системи: рівні 1–3 з поясненнями | [c4-explanations.md](docs/homework-2/c4-explanations.md) |
| ДЗ-3 | Architecture Decision Records | [ADR-001](docs/homework-3/ADR-001.md), [ADR-002](docs/homework-3/ADR-002.md), [ADR-003](docs/homework-3/ADR-003.md) |
| ДЗ-4 | Архітектурні характеристики, QAS, перегляд ADR і C4 | [characteristics-and-qas.md](docs/homework-4/characteristics-and-qas.md), [ADR-004](docs/homework-4/ADR-004.md), [ADR-005](docs/homework-4/ADR-005.md) |
| ДЗ-5 | Архітектурний стиль: три тести та ADR | [ADR-006](docs/homework-5/ADR-006.md) |
| ДЗ-6 | Шви: таблиця тікетів, межа даних, оновлена C4-модель | [seams.md](docs/homework-6/seams.md), [C4_v2.drawio](docs/homework-6/C4_v2.drawio) |
| ДЗ-7 | Таблиця збоїв: видача з післяплатою як сага з компенсаціями | [ADR-007](docs/homework-7/ADR-007.md) |
| Ката №1 | Voltline CNOP у стилі модульного моноліту | [voltline-modular-monolith.md](docs/kata-1/voltline-modular-monolith.md), [cnop-containers.drawio](docs/kata-1/cnop-containers.drawio) |

### ДЗ-1. Вимоги

[docs/homework-1/requirements.md](docs/homework-1/requirements.md)

1. Actors — основні та допоміжні актори системи.
2. Constraints — законодавчі, бізнесові, технічні та операційні обмеження з прив'язкою до компонентів.
3. Unhappy paths — проблемні сценарії, зокрема 10 архітектурних (конкурентні зміни, повторні запити, збої мережі та зовнішніх сервісів).
4. Functional requirements — функціональні вимоги.
5. Non-functional requirements — вимірювані нефункціональні вимоги з умовами перевірки.

### ДЗ-2. C4-модель

[docs/homework-2/c4-explanations.md](docs/homework-2/c4-explanations.md) — пояснення всіх трьох рівнів разом із діаграмами.

Редагований файл діаграм: [docs/homework-2/C4_1-3_Levels.drawio](docs/homework-2/C4_1-3_Levels.drawio).

**Level 1 — System Context**

![C4 Level 1](docs/homework-2/previews/Level_1.png)

**Level 2 — Container Diagram**

![C4 Level 2](docs/homework-2/previews/Level_2.png)

**Level 3 — Component Diagram**

![C4 Level 3](docs/homework-2/previews/Level_3.png)

### ДЗ-3. Architecture Decision Records

1. [ADR-001 — Зберігання поточного статусу посилки разом з історією змін](docs/homework-3/ADR-001.md)
2. [ADR-002 — Контроль переходів статусів та захист від одночасних змін](docs/homework-3/ADR-002.md)
3. [ADR-003 — Надійне асинхронне надсилання сповіщень через Notification Worker](docs/homework-3/ADR-003.md)

### ДЗ-4. Архітектурні характеристики

[docs/homework-4/characteristics-and-qas.md](docs/homework-4/characteristics-and-qas.md)

1. Десять архітектурних характеристик і механізми, якими кожна змінює структуру системи.
2. Три головні характеристики — Data Integrity, Responsiveness, Availability — наслідки відмови від решти та конфлікти між обраними.
3. Три Quality Attribute Scenarios із шести частин і сценарій для характеристики, якою жертвуємо (Scalability).
4. Перегляд C4-моделі та ADR-001…003.

Нові рішення за результатами перегляду:

1. [ADR-004 — Реплікація PostgreSQL та автоматичне перемикання при відмові](docs/homework-4/ADR-004.md)
2. [ADR-005 — Розділення читання та запису для відстеження посилок](docs/homework-4/ADR-005.md)

### ДЗ-5. Архітектурний стиль

[ADR-006 — Модульний моноліт з окремим Notification Worker](docs/homework-5/ADR-006.md): яка форма вже намальована, три тести (звичайний день, збій, зміна), який тест система не проходить і чому це прийнятно в числах.

### ДЗ-6. Шви та оновлена C4-модель

[docs/homework-6/seams.md](docs/homework-6/seams.md)

1. Місце системи на шкалі «моноліт — мікросервіси».
2. Таблиця з 10 тікетів: що змінюється разом, а що окремо.
3. Один шов — сповіщення (Outbox → Worker): власники даних, команда, нові проблеми на межі.
4. Що змінилось у C4-моделі після ДЗ-4–6 і чому.

Оновлений файл діаграм: [docs/homework-6/C4_v2.drawio](docs/homework-6/C4_v2.drawio). Нові та змінені елементи виділено оранжевою рамкою.

**Level 2 — Container Diagram (v2)**

![C4 Level 2 v2](docs/homework-6/previews/Level_2.png)

**Level 3 — Component Diagram (v2)**

![C4 Level 3 v2](docs/homework-6/previews/Level_3.png)

**Deployment — розгортання у трьох зонах**

![Deployment](docs/homework-6/previews/Deployment.png)

### ДЗ-7. Коли збій стається посередині

[ADR-007 — Видача посилки з післяплатою: утримання коштів і сага з компенсаціями](docs/homework-7/ADR-007.md)

1. Потік, що перетинає межу: видача з післяплатою (Backend API → платіжний провайдер, Worker → сервіс сповіщень).
2. ADR: утримати → зафіксувати «Видано» → списати; координатор у модулі «Операції персоналу».
3. Таблиця збоїв: для кожного кроку timeout, retry, ключ ідемпотентності, шлях назад і що бачить користувач.
4. «А якщо відповідь не прийшла?»: спитати власника, звірка кожні 5 хв, людина — менеджер служби підтримки.
5. Де гине дублікат, зокрема повторний скан «Прибуло у відділення».

### Ката №1. Voltline CNOP — модульний моноліт

[docs/kata-1/voltline-modular-monolith.md](docs/kata-1/voltline-modular-monolith.md)

1. Три характеристики за пріоритетом (Data integrity, Availability, Maintainability) з тестом в один рядок для кожної.
2. Контейнерна діаграма з межею довіри.
3. Де живе рішення про гроші — модуль «Білінг», `UNIQUE(session_id)` в одній транзакції.
4. Три кроки та їхня ціна; відповіді на дві атаки з картки.
5. Рядок з оцінкою 1 — незалежне масштабування та ізоляція розгортання — і план із тригерами.

![Voltline CNOP — контейнери](docs/kata-1/cnop-containers.png)

## Як відкрити Draw.io-файл

Файл [C4_1-3_Levels.drawio](docs/homework-2/C4_1-3_Levels.drawio) містить три вкладки — Level 1, Level 2 і Level 3.

**Варіант 1. У браузері**

1. Завантажте файл: відкрийте його на GitHub і натисніть «Download raw file».
2. Перейдіть на [app.diagrams.net](https://app.diagrams.net).
3. Виберіть «File → Open from → Device» і вкажіть завантажений файл.

**Варіант 2. Без завантаження**

На [app.diagrams.net](https://app.diagrams.net) виберіть «File → Open from → URL» і вставте посилання на raw-версію файлу:

```text
https://raw.githubusercontent.com/BodiaRudiak/Nova_Poshta-Rudiak_Bohdan/main/docs/homework-2/C4_1-3_Levels.drawio
```

**Варіант 3. Локально**

Відкрийте файл у застосунку [draw.io Desktop](https://github.com/jgraph/drawio-desktop/releases) або в VS Code з розширенням «Draw.io Integration».

Між рівнями перемикаються вкладками внизу вікна.

## Структура репозиторію

```text
Nova_Poshta-Rudiak_Bohdan/
├── README.md
└── docs/
    ├── homework-1/
    │   └── requirements.md
    ├── homework-2/
    │   ├── c4-explanations.md
    │   ├── C4_1-3_Levels.drawio
    │   └── previews/
    │       ├── Level_1.png
    │       ├── Level_2.png
    │       └── Level_3.png
    ├── homework-3/
    │   ├── ADR-001.md
    │   ├── ADR-002.md
    │   └── ADR-003.md
    ├── homework-4/
    │   ├── characteristics-and-qas.md
    │   ├── ADR-004.md
    │   └── ADR-005.md
    ├── homework-5/
    │   └── ADR-006.md
    ├── homework-6/
    │   ├── seams.md
    │   ├── C4_v2.drawio
    │   └── previews/
    │       ├── Level_2.png
    │       ├── Level_3.png
    │       └── Deployment.png
    ├── homework-7/
    │   └── ADR-007.md
    └── kata-1/
        ├── voltline-modular-monolith.md
        ├── cnop-containers.drawio
        └── cnop-containers.png
```
