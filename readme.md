# Task Tracker Reactive

Неблокирующий task-management API на Spring WebFlux + MongoDB Reactive.

## Стек технологий

| Слой | Технологии |
|------|-----------|
| Backend | Java 17, Spring Boot 3.x |
| Реактивность | Spring WebFlux, Project Reactor (Mono, Flux) |
| База данных | MongoDB Reactive |
| Security | Spring Security (ROLE_MANAGER, ROLE_USER) |
| Прочее | MapStruct, Lombok |

## Как запустить

### 1. Требования
- Java 17+, Maven 3.8+, MongoDB

### 2. Настроить `application.yaml`

```yaml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/task_tracker
```

### 3. Запустить

```bash
mvn spring-boot:run
```

## API

| Метод | Эндпоинт | Роль | Описание |
|-------|----------|------|----------|
| GET | `/api/tasks` | MANAGER, USER | Список всех задач |
| GET | `/api/tasks/{id}` | MANAGER, USER | Задача по ID (с author и assignee) |
| POST | `/api/tasks` | MANAGER | Создать задачу |
| PUT | `/api/tasks/{id}` | MANAGER | Обновить задачу |
| DELETE | `/api/tasks/{id}` | MANAGER | Удалить задачу |
| POST | `/api/tasks/{id}/observers` | MANAGER, USER | Добавить наблюдателя |
| GET | `/api/users` | MANAGER | Список пользователей |

## Ключевые решения

**Mono.zip для параллельной загрузки:** при получении задачи author и assignee загружаются одновременно, не последовательно — устраняет N+1 проблему.

**Fallback при отсутствии пользователя:** если author или assignee не найден в БД — создаётся dummy User с email `{id}@tasktracker.com` вместо 500-ошибки.

**@ReadOnlyProperty:** поле `createdAt` защищено от перезаписи при обновлении задачи.

## Запуск тестов

```bash
mvn test
```

Тесты используют StepVerifier для проверки реактивных Mono/Flux.
