[Все работы](README.md)

# Практическая работа. DevTools для тестировщика

Проверил, какие данные отправляет учебная форма, что возвращает сервер и как браузер хранит введённое имя. Номер задания ведёт к снимку экрана.

## Расхождения с заданием

| № | Проверка | Ожидалось | На снимке |
| --- | --- | --- | --- |
| [01](homework%2025.11/screens/01.jpg) | Метод запроса | `POST` | `PUT` |
| [02](homework%2025.11/screens/02.jpg) | Статус ответа | `201 Created` | `200 OK` |
| [04](homework%2025.11/screens/04.jpg) | Формат ответа | JSON | XML с элементом `<QaStudioStudent>` |
| [13](homework%2025.11/screens/13.jpg) | Цвет фона кнопки | `#F28338` | `#DE732A` |

## Остальные проверки

| № | Раздел DevTools | Результат |
| --- | --- | --- |
| [03](homework%2025.11/screens/03.jpg) | Network · Payload | Тело запроса содержит JSON `{"name":"Ivan"}`. |
| [05](homework%2025.11/screens/05.jpg) | Network · Headers | У cookie `devtools_session_id` есть флаги `HttpOnly` и `Secure`. Срок действия по `Max-Age` составляет 365 дней. |
| [06](homework%2025.11/screens/06.jpg) | Network · Headers | Браузер отправил заголовок `X-User-Id`. |
| [07](homework%2025.11/screens/07.jpg) | Network · Headers | Сервер вернул заголовок `X-Request-Id`. |
| [08](homework%2025.11/screens/08.jpg) | Network · Payload | В строке запроса есть параметр `section=3`. |
| [09](homework%2025.11/screens/09.jpg) | Application · Local Storage | В хранилище видна запись `name` со значением `Ivan`. |
| [12](homework%2025.11/screens/12.jpg) | Device Toolbar | При ширине 400 пикселей поле «Имя» и кнопка «Отправить» стоят в одной строке. |
| [14](homework%2025.11/screens/14.jpg) | Elements · Styles | Шрифт заголовка совпадает с макетом. DevTools показывает `SuisseIntl`, 24 пикселя. |

## Что стоит перепроверить

- [10 · Session Storage](homework%2025.11/screens/10.jpg). Форма сообщает об успешном сохранении имени Ivan. В таблице Session Storage ключа `name` не видно.
- [11 · Кэш браузера](homework%2025.11/screens/11.jpg). Заголовок `Cache-Control: no-cache` относится к запросу `favicon-light.png`. Для проверки фотографии нужно открыть запрос самой фотографии при обычном обновлении страницы.
