## Таблица маршрутов

| Сущность | Таблица БД | Маршрут |
|----------|------------|---------|
| User | users | `/api/users` |
| User | users | `/api/users` |
| User | users | `/api/users/{id}` |
| User | users | `/api/users/{id}` |
| User | users | `/api/users/{id}` |
| User | users | `/api/users/{id}/avatar` |
| Post | posts | `/api/posts` | GET |
| Post | posts | `/api/posts` | POST |
| Post | posts | `/api/posts/{id}` | GET |
| Post | posts | `/api/posts/{id}` | PUT |
| Post | posts | `/api/posts/{id}` | DELETE |
| Post | posts | `/api/users/{id}/posts` | GET |
| FriendGroup | friend_groups | `/api/friend-groups` | GET |
| FriendGroup | friend_groups | `/api/friend-groups` | POST |
| FriendGroup | friend_groups | `/api/friend-groups/{id}` | GET |
| FriendGroup | friend_groups | `/api/friend-groups/{id}` | PUT |
| FriendGroup | friend_groups | `/api/friend-groups/{id}` | DELETE |
| GroupMember | group_members | `/api/friend-groups/{groupId}/members` | GET |
| GroupMember | group_members | `/api/friend-groups/{groupId}/members` | POST |
| GroupMember | group_members | `/api/friend-groups/{groupId}/members/{userId}` |

## Сопоставление вариантов использования с конечными точками

| Актор | Use case | Маршрут | HTTP-запрос | Аутентификация |
|-------|----------|---------|-------------|----------------|
| Пользователь | Регистрация | `/api/auth/register` | POST | Нет |
| Пользователь | Вход в систему | `/api/auth/login` | POST | Нет |
| Пользователь | Выход из системы | `/api/auth/logout` | POST | Да |
| Пользователь | Просмотр профиля | `/api/users/{id}` | GET | Да |
| Пользователь | Редактирование профиля | `/api/users/{id}` | PUT | Да |
| Пользователь | Загрузка аватара | `/api/users/{id}/avatar` | POST | Да |
| Пользователь | Создание поста | `/api/posts` | POST | Да |
| Пользователь | Редактирование поста | `/api/posts/{id}` | PUT | Да |
| Пользователь | Удаление поста | `/api/posts/{id}` | DELETE | Да |
| Пользователь | Просмотр ленты | `/api/posts` | GET | Да |
| Пользователь | Просмотр постов пользователя | `/api/users/{id}/posts` | GET | Да |
| Пользователь | Создание группы друзей | `/api/friend-groups` | POST | Да |
| Пользователь | Редактирование группы друзей | `/api/friend-groups/{id}` | PUT | Да |
| Пользователь | Удаление группы друзей | `/api/friend-groups/{id}` | DELETE | Да |
| Пользователь | Просмотр групп друзей | `/api/friend-groups` | GET | Да |
| Пользователь | Добавление друга в группу | `/api/friend-groups/{groupId}/members` | POST | Да |
| Пользователь | Удаление друга из группы | `/api/friend-groups/{groupId}/members/{userId}` | DELETE | Да |
| Пользователь | Просмотр участников группы | `/api/friend-groups/{groupId}/members` | GET | Да |

## Примечания по реализации

### Аутентификация
- Все маршруты, отмеченные "Да", требуют JWT-токен или сессионную аутентификацию
- Для защищенных endpoints необходим механизм проверки валидности токена

### Авторизация
- Пользователи могут редактировать/удалять только свои посты и группы
- Владельцы групп могут управлять участниками
- Проверка прав доступа к приватным постам на основе `audience_type`

### Валидация
- Проверка корректности `audience_type` при создании/редактировании постов
- Валидация типов медиафайлов (`photo`, `video`, `link`)
- Проверка существования связанных сущностей (user_id, post_id, group_id)