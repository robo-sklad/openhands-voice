# Голос для OpenHands

Одностраничное приложение: говоришь задачу голосом, OpenHands Cloud её выполняет, ответ читается вслух.

Адрес: https://robo-sklad.github.io/openhands-voice/

## Как пользоваться

1. Открой адрес в Chrome (Android) или Safari (iPhone). Нужен HTTPS — GitHub Pages его даёт.
2. Нажми «Настройки» и впиши:
   - **Адрес OpenHands Cloud** — `https://app.all-hands.dev`;
   - **API-ключ** — создаётся в OpenHands Cloud: Settings → API Keys;
   - **Репозиторий** — необязательно, формат `владелец/репозиторий`;
   - **Язык речи** — русский по умолчанию;
   - **Слушать снова после ответа** — режим разговора без нажатий.
3. Нажми «Говорить», скажи задачу, отпусти — агент запустится, ответ будет озвучен.
4. Разреши доступ к микрофону при первом запросе.

Настройки хранятся только в localStorage браузера. API-ключ никуда, кроме OpenHands Cloud, не отправляется.

## Добавить на домашний экран

- Android/Chrome: меню → «Добавить на главный экран».
- iPhone/Safari: «Поделиться» → «На экран «Домой»».

## Что внутри

`index.html` — единственный файл приложения: Web Speech API (распознавание и синтез речи) и OpenHands Cloud API v1
(`POST /api/v1/app-conversations`, опрос `start-tasks`, `GET /api/v1/conversation/{id}/events/search`).
Сборка и публикация — `.github/workflows/pages.yml`.
