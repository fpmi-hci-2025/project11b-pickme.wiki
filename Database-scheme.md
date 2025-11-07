
## Логическая модель данных

| Сущность          | Таблица БД         | Поле               | Смысл поля                                       | Тип данных                     |
|-------------------|--------------------|--------------------|--------------------------------------------------|--------------------------------|
| User              | users              | id                 | Уникальный идентификатор пользователя            | VARCHAR(36) / UUID             |
|                   |                    | name               | Имя или никнейм пользователя                     | VARCHAR(100)                   |
|                   |                    | avatar             | URL аватара пользователя                         | TEXT                           |
|                   |                    | email              | Email пользователя                               | VARCHAR(255)                   |
|                   |                    | created_at         | Дата и время создания учетной записи             | TIMESTAMP                      |
| Post              | posts              | id                 | Уникальный идентификатор поста                   | VARCHAR(36) / UUID             |
|                   |                    | user_id            | Идентификатор автора поста                       | VARCHAR(36) / UUID → users.id  |
|                   |                    | text               | Текстовый контент поста                          | TEXT                           |
|                   |                    | audience_type      | Тип аудитории: 'private', 'friends', 'public'    | ENUM('private', 'friends', 'public') |
|                   |                    | created_at         | Дата и время публикации поста                    | TIMESTAMP                      |
| Media             | media              | id                 | Уникальный идентификатор медиа-элемента          | VARCHAR(36) / UUID             |
|                   |                    | post_id            | Идентификатор поста, к которому прикреплено медиа| VARCHAR(36) / UUID → posts.id  |
|                   |                    | url                | URL медиа-файла (фото, видео, ссылка)            | TEXT                           |
|                   |                    | media_type         | Тип медиа: 'photo', 'video', 'link'              | ENUM('photo', 'video', 'link') |
| FriendGroup       | friend_groups      | id                 | Уникальный идентификатор группы                  | VARCHAR(36) / UUID             |
|                   |                    | owner_id           | Идентификатор владельца группы                  | VARCHAR(36) / UUID → users.id  |
|                   |                    | name               | Название группы (например, «Друзья», «Универ»)   | VARCHAR(50)                    |
| GroupMember       | group_members      | group_id           | Идентификатор группы                             | VARCHAR(36) / UUID → friend_groups.id |
|                   |                    | user_id            | Идентификатор пользователя в группе              | VARCHAR(36) / UUID → users.id  |
| PostAudienceGroup | post_audience_groups | post_id          | Идентификатор поста                              | VARCHAR(36) / UUID → posts.id  |
|                   |                    | group_id           | Идентификатор группы, для которой предназначен пост | VARCHAR(36) / UUID → friend_groups.id |


## Физическая модель данных в виде диаграммы ER
<img width="1100" height="700" alt="Screenshot 2025-11-07 at 20 45 45" src="https://github.com/user-attachments/assets/60f88604-38c2-4dbe-9d5d-ba4b54abea40" />
