# Hevy API: выписка

Сверено 19.12.2026. Источники: [authentication](https://developers.hevy.com/authentication), [rate-limits](https://developers.hevy.com/rate-limits), [terms](https://developers.hevy.com/terms), [openapi.json](https://developers.hevy.com/openapi.json) (версия 0.0.1). Живыми запросами ничего не проверено.

## OAuth

Authorization code. PKCE в документации не упомянут.

| Шаг | Запрос |
|---|---|
| Авторизация | `GET https://hevy.com/oauth/authorize?client_id&redirect_uri&state` |
| Отказ | возврат с `error=access_denied` |
| Код | одноразовый, живёт 10 минут |
| Токен | `POST https://hevy.com/api/token`, `grant_type=authorization_code`, `code`, `client_id`, `client_secret` (только с сервера) |
| Обновление | `grant_type=refresh_token`; refresh token **одноразовый**, новый сохранить до использования access token; не обновлять один токен параллельно |

- Access token живёт 1 час, передаётся как `Authorization: Bearer`.
- Ответ содержит `user_id`, `username`, `profile_pic`.
- `redirect_uri` должен совпадать с одним из заданных в приложении.
- Скоупы выбираются при создании приложения, пользователь видит их перед подключением.
- Пользователь отключает приложение в Hevy: «Apps and AI plugins».

## Скоупы

`modify-*` включает соответствующий `read-*`.

| Скоуп | Эндпоинты | MVP |
|---|---|---|
| `read-workout` | GET workouts, count, events, {id}; exercise_history | да |
| `modify-workout` | POST/PUT workouts, images | нет |
| `read-routine` | GET routines, routine_folders | входит в modify |
| `modify-routine` | POST/PUT routines; POST routine_folders | да |
| `read-exercise` | GET exercise_templates, pinned_notes | да |
| `modify-exercise` | POST свои упражнения; POST/PUT/DELETE pinned_notes | нет |
| `read-body-measurement` / `modify-body-measurement` | замеры тела | нет (данные о здоровье) |
| `read-profile` | GET user/info: имя, единицы, `is_pro` | да |

## Эндпоинты (`https://api.hevyapp.com`)

| Объект | Чтение | Создание | Изменение | Удаление |
|---|---|---|---|---|
| Тренировки | `GET /v1/workouts`, `/count`, `/events?since=`, `/{id}` | POST | PUT `/{id}` | **нет** |
| Программы (routines) | `GET /v1/routines`, `/{id}` | POST | **PUT `/{id}`** | **нет** |
| Папки | `GET /v1/routine_folders`, `/{id}` | POST (встаёт первой) | **нет** | **нет** |
| Упражнения | `GET /v1/exercise_templates`, `/{id}` | POST | **нет** | **нет** |
| История | `GET /v1/exercise_history/{templateId}?start_date&end_date` | | | |
| Замеры тела | `GET /v1/body_measurements`, `/{date}` | POST (409, если дата занята) | PUT (перезаписывает все поля) | **нет** |
| Закреплённые заметки | GET | POST | PUT | DELETE |
| Профиль | `GET /v1/user/info` | | | |

- Многонедельных программ Hevy (programs) в API нет, есть только routines и папки.
- Подход в routine: тип, вес, повторы или `rep_range`, дистанция, длительность. Упражнение: `rest_seconds`, заметки, суперсет.
- Упражнение в каталоге: тип, основная и дополнительные мышцы, оборудование. **Меток движения (над головой, выпад и т.п.) нет** — размечаем сами.

## Лимиты

Фиксированное окно; превышение — 429 с пустым телом без `Retry-After`.

| Что | Лимит | На что |
|---|---|---|
| Все запросы | 1000 / 5 мин | IP (общий на всех пользователей сервера) |
| POST routines | 40 / 5 мин | аккаунт |
| PUT routines | 20 / 5 мин | аккаунт |
| POST routine_folders | 20 / 5 мин | аккаунт |
| POST workouts | 1000 / сутки | аккаунт |
| POST pinned_notes | 100 / 5 мин | аккаунт |
| Картинки | 100 / сутки | аккаунт |

Лимиты бесплатного аккаунта: 4 routines (POST вернёт 403; routines внутри programs не считаются), 7 своих упражнений.

## Пагинация

`page` (с 1) и `pageSize`. Максимум: 10 для workouts, events, routines, folders, body_measurements; 100 для exercise_templates и pinned_notes. exercise_history без страниц, фильтр по датам.

## Вебхуки

`workout.created`, подпись `Hevy-Signature` (HMAC-SHA256 тела, ключ — client secret). Pro не нужен. Ответ 200 за 5 секунд, 3 повтора, потом URL удаляется. Для MVP не нужны.

## Условия разработчика, влияющие на проект

- До открытия другим пользователям нужно одобрение Hevy; без него до 10 аккаунтов.
- AI-функции: данные только для запрошенного ответа; сообщить пользователю, какой провайдер их получает и сколько хранят он и мы; запретить провайдеру повторное использование.
- Нужна опубликованная политика приватности; при отключении удалять полученные данные.
- Данные о здоровье — только по явному согласию. Пользователи с 16 лет.
- Непрерывное зеркалирование тренировок и программ одобряют неохотно: читать по запросу, не копировать историю.
- Секреты и токены не в репозитории и не в логах.
- «Hevy» в названии можно, если ясно, что это независимое приложение; логотип Hevy в свой логотип нельзя.

## Не подтверждено

- **Противоречие по Pro:** terms §4 требует Hevy Pro для создания интеграции, правила конкурса говорят, что на время конкурса не нужен. Спросить в Discord.
- Разрешён ли `http://localhost` как redirect URI, сколько URI можно задать, можно ли менять скоупы позже.
- Есть ли эндпоинт отзыва токена и срок жизни refresh token.
- Заменяет ли PUT routine список упражнений целиком и переносит ли `folder_id`.
- Одинаковы ли id встроенных упражнений у всех аккаунтов.
- Сколько длится ревью приложения.
