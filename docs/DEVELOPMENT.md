# Разработка «Впору»

**Версия:** 0.2  
**Дата:** 23.12.2026  
**Статус:** руководство для реализации MVP

Этот документ описывает целевой процесс разработки. Команды ниже актуальны после инициализации Flutter-проекта в репозитории.

## 1. Требования к окружению

### Обязательно

- Flutter SDK (stable), Dart SDK из поставки Flutter.
- Git.
- IDE: VS Code / Android Studio / IntelliJ IDEA (любая с Flutter/Dart плагинами).

### По платформам

- **Windows:** Visual Studio с компонентами Desktop development with C++ (для Windows desktop сборки).
- **Android:** Android Studio + Android SDK + эмулятор/устройство.
- **iOS/macOS:** macOS + Xcode + CocoaPods (для сборки и запуска).
- **Linux:** toolchain для Flutter Linux desktop (clang/cmake/ninja/pkg-config и зависимости GTK) по актуальной инструкции Flutter.

Проверка окружения:

```bash
flutter --version
flutter doctor
```

## 2. Быстрый старт (после создания Flutter-проекта)

```bash
git clone <repo-url>
cd vporu
flutter pub get
flutter run
```

Полезные команды:

```bash
flutter analyze
dart format .
flutter test
flutter test integration_test
```

Запуск на конкретной платформе:

```bash
flutter run -d windows
flutter run -d android
flutter run -d ios
flutter run -d macos
flutter run -d linux
```

## 3. Структура репозитория

Текущая (этап документации):

```text
vporu/
  README.md
  CHANGELOG.md
  .gitignore
  docs/
```

Целевая (после инициализации кода):

```text
vporu/
  lib/
  test/
  integration_test/
  android/ ios/ windows/ macos/ linux/
  pubspec.yaml
  pubspec.lock
  analysis_options.yaml
  docs/
```

## 4. Правила реализации

- Не размещать бизнес-логику в виджетах.
- Следовать слоям из [ARCHITECTURE.md](ARCHITECTURE.md).
- Любое изменение правил данных/поведения сначала отражать в документах (`DATA_MODEL.md`, `ALGORITHMS.md`, `PRODUCT_SPEC.md`) или ADR.
- Не добавлять сетевые зависимости/телеметрию в MVP.
- Пользовательские строки — через l10n/константы (русский по умолчанию).

## 5. Стиль кода

- Dart formatter: `dart format .`
- Линтер: `flutter analyze` (на базе `flutter_lints` или эквивалентного набора проекта).
- Именование:
  - файлы: `snake_case.dart`
  - классы/enum: `PascalCase`
  - переменные/методы: `camelCase`
  - константы: `lowerCamelCase`/`SCREAMING_SNAKE_CASE` только где уместно по Dart conventions.
- Предпочитать маленькие чистые функции для domain-логики.
- Не подавлять предупреждения линтера без причины.

## 6. Git-процесс

Рекомендуемый простой поток:

- ветка `main` — стабильное состояние;
- рабочие ветки: `feat/...`, `fix/...`, `docs/...`, `chore/...`;
- коммиты — атомарные, с понятным сообщением.

Примеры сообщений:

```text
docs: add testing matrix for reminders
feat: implement quick input parser
fix: prevent duplicate next recurring instance
```

Перед merge/push:

```bash
dart format .
flutter analyze
flutter test
```

## 7. Definition of Done (DoD)

Задача считается готовой, когда:

- реализовано поведение из спецификации/issue;
- добавлены/обновлены тесты (или обосновано, почему не нужно);
- `flutter analyze` и релевантные тесты проходят;
- документация обновлена при изменении поведения/данных;
- нет регрессий в критических сценариях MVP (см. [TESTING.md](TESTING.md));
- изменения вручную проверены минимум на одной desktop и одной mobile платформе (для UI/flow задач).

## 8. Работа с данными и миграциями

- Любое изменение схемы БД сопровождается Drift-миграцией.
- Миграция должна иметь тест.
- Изменения формата backup отражаются в [DATA_MODEL.md](DATA_MODEL.md) и `CHANGELOG.md`.
- Импорт всегда должен быть безопасным: ошибка не разрушает текущие данные.

## 9. Релизы (целевой процесс)

### Версионирование

- Семантическое версионирование: `MAJOR.MINOR.PATCH`.
- До стабильного релиза: `0.x.y`.

### Чеклист релиза

1. Обновить `CHANGELOG.md`.
2. Проверить версии/метаданные приложения (`pubspec.yaml`, платформенные конфиги).
3. Прогнать `flutter analyze` и тесты.
4. Выполнить ручной smoke по [TESTING.md](TESTING.md).
5. Собрать артефакты:
   - Windows: desktop build / MSIX (по выбранной стратегии);
   - Android: APK/AAB;
   - iOS/macOS: архивы через Xcode (на macOS).
6. Проверить установку/запуск и базовые уведомления на целевых платформах.

## 10. Секреты и конфигурация

- В MVP нет серверных ключей и внешних API.
- Не коммитить локальные файлы IDE, build-артефакты, подписи/сертификаты.
- Если позже появятся платформенные ключи/сертификаты, хранить их вне репозитория и документировать процесс отдельно.

## 11. Документация

- `docs/README.md` — навигатор.
- `PRODUCT_SPEC.md` — что должно работать.
- `ARCHITECTURE.md` / `DATA_MODEL.md` / `ALGORITHMS.md` — как должно работать.
- `DECISIONS.md` — почему выбрано именно так.
- `CHANGELOG.md` — что изменилось.

При расхождении: поведение фиксируем в спеках и ADR, затем синхронизируем код.
