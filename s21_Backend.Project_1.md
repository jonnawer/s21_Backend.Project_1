# Backend.Project_1

В данном проекте тебе предстоит сформировать ряд коллекций запросов в Postman'е для получения данных как с публичных API без авторизации, так и с авторизацией. Ты познакомишься с концепциями протокола HTTP, его методами и форматами данных, которыми он оперирует, а также рассмотришь средства разработчика в Google Chrome.


# Part1. News API

**Шаг 1**. Скачать Postman, авторизоваться, создать новую коллекцию для _Part1_.

**Шаг 2**. Далее перейти [по ссылке](https://newsapi.org/) и получить **API KEY** и приложить в качестве bearer token в заголовке авторизации:
![token](./image/Token.png)

**Шаг 3**. _Далее по заданию._ Информацию о параметрах берем [из документации](https://newsapi.org/docs/endpoints/everything).

1.  _Получить все новости по теме linux._ Достаточно параметра **q=Linux**, в ответ на запрос будет получен статус 200 и тело ответа в формате json:
![linux](./image/linux.png)

2.  _Получить все новости по теме «Разработка» на русском языке за последние 15 дней_: 
* q=Разработка
* from=2025-07-20
* to=2025-08-04
* language=ru

![razrabotka](./image/razraborka.png)

3.  _Получить все новости по теме linux на русском языке на 3 странице, на каждой из которых по 10 новостей:_
![linux_page](./image/linux_page.png)

4.  _Получить все заголовки новостей для страны Россия по теме «наука» (science):_
![ru_nauka](./image/ru_nauka.png)

# Part2. Инструменты разработчика

**Шаг 1**. Зайти на сайт hh.ru, открыть открыть консоль разработчика (F12), выбрать вкладку «network» (Сеть), указать фильтр на Fetch/XHR.

**Шаг 2**. Найти любую вакансию, кликнуть "Связаться" (нужно быть авторизованным) и скопировать url:
![zapros_hh](./image/zapros_hh.png)

**Шаг 3**. Вставить запрос в постман:
![otvet](./image/otvet.png)

# Part3. Телеграм-бот

_Полезные ресурсы:_
* [Telegram API](https://core.telegram.org/api)
* [Как обращаться с BotFather](https://core.telegram.org/bots/features#botfather)
* [Методы Telegram API](https://core.telegram.org/methods)

1. Создать бота через **BotFather**: /start -> /new_bot. Сохранить токен - он нужен для последующих пунктов.
2. Получить информацию о боте ([метод getMe](https://core.telegram.org/bots/api#making-requests)): 
![bot1](./image/bot1.png)

3. Отправить сообщение боту (например, просто /start) - нужно для следующего пункта.
4. Найти информацию о себе в ответе на [метод getUpdates](https://core.telegram.org/bots/api#getupdates). Сохранить user_id и chat_id - нужно для следующего пункта.
![bot2](./image/bot2.png)

5. Отправить себе сообщение от имени бота [метод sendMessage](https://core.telegram.org/bots/api#sendmessage). Внимание: POST запрос
![bot3](./image/bot3.png)

6. Отправить себе фотографию от имени бота [метод sendphoto](https://core.telegram.org/bots/api#sendphoto). Файл прикрепить в разделе **Body** через form-data:
![bot4](./image/bot4.png)

7. Прикрепить pdf-документ:
![bot6](./image/bot6.png)

8. Прикрепить docx-файл [метод senddocument](https://core.telegram.org/bots/api#senddocument):
![bot5](./image/bot5.png)

9. Получить фотографии с аватарки [методом getUserProfilePhotos](https://core.telegram.org/bots/api#getuserprofilephotose): 
![bot7](./image/bot7.png)