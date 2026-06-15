# Задание 1. Рефакторинг системы управления онлайн-курсами

## 1. Краткий анализ исходной системы

В текущей реализации класс `CourseManager` нарушает принцип единственной ответственности (SRP): он одновременно создаёт курсы, хранит данные, считает оценки, отправляет уведомления и проводит оплату. Это «God Object».

Присутствуют все перечисленные проблемы:

| Проблема | Проявление |
|---|---|
| Смешение обязанностей | Один класс отвечает за CRUD, бизнес-логику, уведомления и платежи |
| Жёсткое создание объектов | `if (type == "online") ... else if (type == "offline") ...` |
| Фиксированный алгоритм оценки | Один метод расчёта для всех типов курсов |
| Встроенные уведомления | `sendEmail(...)` вызывается прямо из бизнес-методов |
| Прямая работа с платежами | Конкретные классы внешнего API вызываются из `CourseManager` |
| Дублирование | Повторяющиеся проверки, сохранение, уведомления в разных методах |

---

## 2. Диаграмма классов (новая архитектура)

```mermaid
classDiagram
    direction TB

    class CourseService {
        +enrollStudent(userId, courseId)
        +completeCourse(userId, courseId)
        +calculateGrade(userId, courseId)
    }

    class CourseFactory {
        <<interface>>
        +createCourse(data) Course
    }

    class OnlineCourseFactory {
        +createCourse(data) Course
    }

    class OfflineCourseFactory {
        +createCourse(data) Course
    }

    class CourseFactoryRegistry {
        +register(type, factory)
        +create(type, data) Course
    }

    class Course {
        <<interface>>
        +getId()
        +getType()
        +getGradingStrategy() GradingStrategy
    }

    class OnlineCourse
    class OfflineCourse

    class GradingStrategy {
        <<interface>>
        +calculate(scores) float
    }

    class WeightedAverageStrategy
    class ExamOnlyStrategy

    class EventPublisher {
        +subscribe(observer)
        +notify(event)
    }

    class NotificationObserver {
        <<interface>>
        +onEvent(event)
    }

    class EmailObserver
    class PushObserver

    class PaymentGateway {
        <<interface>>
        +pay(amount, userId) PaymentResult
    }

    class StripePaymentAdapter

    class CourseRepository {
        <<interface>>
        +save(course)
        +findById(id)
    }

    class UserRepository {
        <<interface>>
        +findById(id)
    }

    CourseService --> CourseFactoryRegistry
    CourseService --> CourseRepository
    CourseService --> UserRepository
    CourseService --> PaymentGateway
    CourseService --> EventPublisher

    CourseFactoryRegistry --> CourseFactory
    OnlineCourseFactory ..|> CourseFactory
    OfflineCourseFactory ..|> CourseFactory
    OnlineCourseFactory ..> OnlineCourse
    OfflineCourseFactory ..> OfflineCourse

    OnlineCourse ..|> Course
    OfflineCourse ..|> Course
    Course --> GradingStrategy

    WeightedAverageStrategy ..|> GradingStrategy
    ExamOnlyStrategy ..|> GradingStrategy

    EventPublisher --> NotificationObserver
    EmailObserver ..|> NotificationObserver
    PushObserver ..|> NotificationObserver

    StripePaymentAdapter ..|> PaymentGateway
```

---

## 3. Основные классы и их ответственность

| Класс / интерфейс | Ответственность |
|---|---|
| `CourseService` | Оркестрация сценариев: регистрация, прохождение, расчёт оценки. Не знает деталей email, Stripe и конкретных типов курсов |
| `CourseFactory` + реализации | Создание курсов нужного типа без `if/else` в сервисе |
| `CourseFactoryRegistry` | Регистрация и выбор фабрики по типу курса |
| `Course` / `OnlineCourse` / `OfflineCourse` | Доменные сущности курса |
| `GradingStrategy` + реализации | Алгоритмы расчёта итоговой оценки |
| `EventPublisher` + `NotificationObserver` | Публикация событий и доставка уведомлений по каналам |
| `PaymentGateway` + `StripePaymentAdapter` | Абстракция оплаты и адаптация внешнего API |
| `CourseRepository`, `UserRepository` | Хранение и доступ к данным (устраняет дублирование CRUD-логики) |

---

## 4. Используемые паттерны

| Паттерн | Где используется | Какую задачу решает |
|---|---|---|
| **Factory Method** | `OnlineCourseFactory`, `OfflineCourseFactory` | Создание курсов без условных конструкций; новый тип = новая фабрика, без изменения `CourseService` |
| **Strategy** | `GradingStrategy` и его реализации | Алгоритм оценки выбирается и меняется независимо от основной логики |
| **Observer** | `EventPublisher` + `NotificationObserver` | Уведомления отделены от бизнес-логики; новый канал = новый observer |
| **Adapter** | `StripePaymentAdapter` implements `PaymentGateway` | Изоляция внешнего платёжного API; смена провайдера не затрагивает `CourseService` |

---

## 5. Таблица «Проблема → Решение»

| Проблема | Решение | Используемый паттерн | Обоснование |
|---|---|---|---|
| Смешение обязанностей в `CourseManager` | Разделение на `CourseService`, репозитории, уведомления, платежи | — (SRP, разделение слоёв) | Каждый класс имеет одну зону ответственности |
| Жёсткое создание курсов через `if/else` | `CourseFactoryRegistry` + фабрики по типам | **Factory Method** | Добавление `WebinarCourse` = новая фабрика + регистрация, без правок существующего кода |
| Фиксированный алгоритм оценки | `GradingStrategy`, инжектируется в курс | **Strategy** | Онлайн-курс может использовать взвешенное среднее, офлайн — только экзамен |
| Уведомления встроены в бизнес-логику | `CourseService` публикует событие; observers отправляют уведомления | **Observer** | Бизнес-логика не знает про email/push; добавление SMS не меняет сервис |
| Прямые вызовы платёжного API | `PaymentGateway` + `StripePaymentAdapter` | **Adapter** | Смена Stripe → PayPal = новый адаптер, `CourseService` не меняется |
| Дублирование логики | Общие операции вынесены в репозитории и сервис | — (DRY) | Проверки, сохранение, публикация событий — в одном месте |

---

## 6. Краткий вывод

Исходный `CourseManager` — монолит с множеством причин для изменения. Новая архитектура разделяет обязанности: сервис оркестрирует сценарии, фабрики создают объекты, стратегии считают оценки, observer рассылает уведомления, adapter изолирует платежи. Система соответствует Open/Closed Principle: расширение (новый тип курса, канал уведомлений, платёжный провайдер) не требует изменения ядра.
