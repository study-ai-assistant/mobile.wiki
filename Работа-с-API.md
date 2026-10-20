# Работа с API

Описание API, правила работы с контрактом и интеграция с LLM ведутся в wiki backend:

- [API](https://github.com/study-ai-assistant/backend/wiki/API) — обзор эндпоинтов
- [Контракт openapi.yaml](https://github.com/study-ai-assistant/backend/blob/main/docs/api/openapi.yaml)
- [Правила «сначала контракт»](https://github.com/study-ai-assistant/backend/blob/main/docs/api/README.md)
- [Запуск сервера локально](https://github.com/study-ai-assistant/backend/wiki/Запуск-и-окружение)

## Что важно для mobile

- Изменения контракта согласуются через Pull Request в backend: минимум один участник mobile ставит approve.
- Пока сервер не готов, клиент можно писать на заглушках по контракту.
- Приложение не хранит и не использует ключи LLM API — все запросы идут через наш сервер.

## Клиент API в приложении

ЗАПОЛНИТЬ после выбора стека: где лежит клиент API, как задаётся адрес сервера, как обрабатываются ошибки (ответственный: ЗАПОЛНИТЬ, mobile).
