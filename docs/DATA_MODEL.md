# Модель данных «Впору»

**Версия:** 0.2  
**Дата:** 23.12.2026  
**Статус:** нормативный документ

Этот документ определяет сущности, поля, ограничения, инварианты, схему локальной БД и формат резервной копии.

Связанные документы: [PRODUCT_SPEC.md](PRODUCT_SPEC.md) · [ALGORITHMS.md](ALGORITHMS.md) · [ARCHITECTURE.md](ARCHITECTURE.md)

## 1. Общие правила

- Источник истины в приложении — локальная SQLite-база (Drift).
- Время хранения:
  - `createdAt`, `updatedAt`, `completedAt`, `snoozeUntil` — UTC (`INTEGER`, миллисекунды Unix epoch) или эквивалентный ISO-вариант; в одной реализации выбрать один формат и применять везде.
  - `dueDate` — локальная календарная дата, строка `YYYY-MM-DD`.
  - `dueTime` — локальное время, строка `HH:MM` (24-часовой формат).
- `dueDate`/`dueTime` не конвертируются в UTC для хранения, чтобы задача не «плыла» при смене часового пояса.
- Просроченность не хранится: она вычисляется от текущего локального времени.
- Все изменения, затрагивающие несколько строк/сущностей (выполнение повтора, импорт, удаление с каскадными эффектами), выполняются транзакционно.

## 2. Сущность `Task`

### 2.1. Поля

| Поле | Тип | Обяз. | По умолчанию | Описание |
|---|---|---:|---|---|
| `id` | integer | да | автоинкремент | Уникальный ID задачи; используется также как base ID уведомления |
| `title` | string | да | — | Название, 1–200 символов после trim |
| `note` | string? | нет | `null` | Заметка, до 2000 символов |
| `dueDate` | string? | нет | `null` | Локальная дата `YYYY-MM-DD` |
| `dueTime` | string? | нет | `null` | Локальное время `HH:MM` |
| `durationMin` | int? | нет | `null` | Оценка длительности, 1..1440 минут |
| `priority` | enum | да | `normal` | `high` \| `normal` \| `low` |
| `status` | enum | да | `active` | `active` \| `done` |
| `remindBeforeMin` | int? | нет | `null` | Минуты до срока: `0,5,10,15,30,60,1440` или `null` |
| `reminderFiredFor` | string? | нет | `null` | Маркер срабатывания для конкретного срока (`dueDate\|dueTime\|remindBeforeMin`) |
| `snoozeUntil` | datetime? | нет | `null` | UTC-время отложенного напоминания |
| `repeat` | enum | да | `none` | `none` \| `daily` \| `weekdays` \| `weekly` \| `monthly` |
| `seriesId` | int? | нет | `null` | ID серии повторов; для первого экземпляра = его `id` |
| `repeatAnchorDay` | int? | нет | `null` | День месяца (1..31) для monthly-повтора |
| `previousInstanceId` | int? | нет | `null` | ID выполненного экземпляра, породившего этот |
| `createdAt` | datetime | да | now UTC | Время создания |
| `updatedAt` | datetime | да | now UTC | Время последнего изменения |
| `completedAt` | datetime? | нет | `null` | Время выполнения |

### 2.2. Инварианты

1. `title.trim().length` в диапазоне 1..200.
2. `note` либо `null`, либо длина 0..2000 (пустая строка может нормализоваться в `null`).
3. `dueTime != null` => `dueDate != null`.
4. `remindBeforeMin != null` => `dueTime != null` (и, следовательно, `dueDate != null`).
5. `durationMin == null` или `1 <= durationMin <= 1440`.
6. `repeat != none` => `dueDate != null`.
7. `repeat == monthly` => `repeatAnchorDay` в 1..31.
8. `repeat == none` => `seriesId == null`, `repeatAnchorDay == null`, `previousInstanceId == null`.
9. `status == done` => `completedAt != null`.
10. `status == active` => `completedAt == null`.
11. `snoozeUntil != null` => задача активна и имеет валидное напоминание.
12. `reminderFiredFor` может быть не `null` только для активной задачи с настроенным напоминанием.
13. `seriesId != null` => задача принадлежит повторяющейся серии; для первого экземпляра допускается `seriesId == id`.

### 2.3. Нормализация при сохранении

- `title` и `note` обрезаются по краям (`trim`).
- Пустая `note` сохраняется как `null`.
- При очистке `dueDate`: также очищаются `dueTime`, `remindBeforeMin`, `reminderFiredFor`, `snoozeUntil`, `repeat`, `seriesId`, `repeatAnchorDay`, `previousInstanceId`.
- При очистке `dueTime`: очищаются `remindBeforeMin`, `reminderFiredFor`, `snoozeUntil`.
- При установке `repeat = none`: очищаются `seriesId`, `repeatAnchorDay`, `previousInstanceId`.
- При включении `monthly` и отсутствии якоря: `repeatAnchorDay = day(dueDate)`.
- При ручном изменении `dueDate` у monthly-задачи: `repeatAnchorDay = day(newDueDate)`.
- Любое изменение данных задачи обновляет `updatedAt`.

## 3. Сущность `Settings`

| Поле | Тип | Обяз. | По умолчанию | Описание |
|---|---|---:|---|---|
| `id` | integer | да | `1` | Единственная строка настроек |
| `dayCapacityMin` | int | да | `360` | Ёмкость дня, 30..1440 |
| `defaultRemindBeforeMin` | int | да | `15` | Значение по умолчанию: `0,5,15,30,60,1440` |
| `autoCarryOverOverdue` | bool | да | `true` | Автоперенос активных просроченных задач на сегодня при смене суток |
| `lastAutoCarryOverDate` | string? | нет | `null` | Локальная дата `YYYY-MM-DD`, когда автоперенос уже выполнялся |
| `schemaVersion` | int | да | текущая | Версия схемы/миграций приложения |
| `updatedAt` | datetime | да | now UTC | Время изменения |

Примечания:
- `defaultRemindBeforeMin` — предустановка для новых задач с временем. Она не обязана входить в тот же набор, что и уже сохранённые значения старых задач (совместимость).
- Дополнительные локальные UI-настройки (например, свёрнутость секций) не являются частью MVP backup и могут храниться отдельно.

## 4. Производные понятия

| Понятие | Правило |
|---|---|
| Активная задача | `status == active` |
| Выполненная задача | `status == done` |
| Сегодняшняя | `dueDate == todayLocal` |
| Завтрашняя | `dueDate == todayLocal + 1 day` |
| Просроченная | активная и `dueDate != null` и момент срока < текущего локального момента |
| Момент срока | если есть `dueTime` — локальные `dueDate dueTime`; если времени нет — конец локального дня `dueDate 23:59:59.999` (или эквивалентное правило «до конца дня не просрочена») |
| Задача без даты | `dueDate == null` |
| Входит в бюджет дня | активная, `dueDate != null`, `dueDate <= todayLocal` |

## 5. Схема SQLite (Drift)

### 5.1. Таблица `tasks`

```sql
CREATE TABLE tasks (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  note TEXT NULL,
  due_date TEXT NULL,                 -- YYYY-MM-DD
  due_time TEXT NULL,                 -- HH:MM
  duration_min INTEGER NULL,
  priority TEXT NOT NULL DEFAULT 'normal',
  status TEXT NOT NULL DEFAULT 'active',
  remind_before_min INTEGER NULL,
  reminder_fired_for TEXT NULL,
  snooze_until INTEGER NULL,          -- UTC millis
  repeat_rule TEXT NOT NULL DEFAULT 'none',
  series_id INTEGER NULL,
  repeat_anchor_day INTEGER NULL,
  previous_instance_id INTEGER NULL,
  created_at INTEGER NOT NULL,        -- UTC millis
  updated_at INTEGER NOT NULL,        -- UTC millis
  completed_at INTEGER NULL           -- UTC millis
);
```

Рекомендуемые индексы:

```sql
CREATE INDEX idx_tasks_status_due ON tasks(status, due_date, due_time);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);
CREATE INDEX idx_tasks_series ON tasks(series_id);
CREATE INDEX idx_tasks_previous_instance ON tasks(previous_instance_id);
CREATE INDEX idx_tasks_reminder ON tasks(status, remind_before_min, snooze_until);
```

### 5.2. Таблица `settings`

```sql
CREATE TABLE settings (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  day_capacity_min INTEGER NOT NULL DEFAULT 360,
  default_remind_before_min INTEGER NOT NULL DEFAULT 15,
  auto_carry_over_overdue INTEGER NOT NULL DEFAULT 1,
  last_auto_carry_over_date TEXT NULL,
  schema_version INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
```

При инициализации БД создаётся строка `settings` с `id = 1`.

## 6. Формат резервной копии (JSON)

### 6.1. Структура

```json
{
  "format": "vporu-backup",
  "version": 1,
  "exportedAt": "2026-12-23T12:00:00.000Z",
  "app": {
    "name": "Vporu",
    "platform": "windows"
  },
  "settings": {
    "dayCapacityMin": 360,
    "defaultRemindBeforeMin": 15,
    "autoCarryOverOverdue": true,
    "lastAutoCarryOverDate": null
  },
  "tasks": [
    {
      "id": 1,
      "title": "Позвонить маме",
      "note": null,
      "dueDate": "2026-12-23",
      "dueTime": "18:00",
      "durationMin": 15,
      "priority": "normal",
      "status": "active",
      "remindBeforeMin": 15,
      "reminderFiredFor": null,
      "snoozeUntil": null,
      "repeat": "none",
      "seriesId": null,
      "repeatAnchorDay": null,
      "previousInstanceId": null,
      "createdAt": "2026-12-23T09:00:00.000Z",
      "updatedAt": "2026-12-23T09:00:00.000Z",
      "completedAt": null
    }
  ]
}
```

### 6.2. Правила экспорта

- Экспортируются все задачи (active + done) и текущие настройки.
- Поля дат/времени в UTC пишутся в ISO 8601 (`...Z`).
- `dueDate`/`dueTime` пишутся как локальные календарные значения без таймзоны.
- Файл именуется `vporu-backup-YYYY-MM-DD.json`.

### 6.3. Правила импорта

Импорт считается валидным только если:

- JSON корректно парсится;
- `format == "vporu-backup"`;
- `version` поддерживается текущей версией приложения;
- `settings` и `tasks` имеют ожидаемые типы;
- каждая задача проходит валидацию инвариантов;
- ссылочные поля (`previousInstanceId`, `seriesId`) либо `null`, либо указывают на существующие задачи в файле.

Поведение:
- импорт **замещает** текущие данные (после явного подтверждения);
- выполняется атомарно: ошибка => старые данные не изменены;
- после успешного импорта уведомления перепланируются с нуля.

### 6.4. Совместимость версий

- `version: 1` — формат MVP.
- Новые необязательные поля в будущих версиях должны добавляться обратно-совместимо.
- Ломающие изменения формата требуют новой версии `version` и мигратора импорта.

## 7. Миграции схемы

- Схема БД версионируется через `schemaVersion`.
- Миграции Drift выполняются последовательно (`from -> to`).
- Перед миграцией рекомендуется создавать резервную копию БД-файла (на этапе реализации).
- Правила миграций:
  - не терять пользовательские данные;
  - новые поля добавлять с безопасными default/nullable;
  - backfill выполнять в транзакции;
  - при неуспехе миграции приложение должно сообщить об ошибке и не повреждать исходные данные.

## 8. Граничные случаи

- Задача без `dueDate` отображается только в «Все / Без даты» и не влияет на бюджет.
- Задача без `durationMin` влияет на счётчик «без оценки», но не на `countedMin`.
- `completedAt` хранится для выполненных задач и может использоваться для группировки «Выполнено сегодня».
- Если у активной задачи `snoozeUntil` в прошлом, при reconcile она считается пропущенным напоминанием.
- При удалении задачи с системным уведомлением ID уведомления освобождается только после отмены schedule.
