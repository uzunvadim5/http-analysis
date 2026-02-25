**Анализ HTTP-запросов**



\## Задание 1 — Wikipedia HTTP

URL: https://en.wikipedia.org/wiki/HTTP  

Метод: GET  

Статус: 200 OK  



**Заголовки запроса:**

\- Host

\- User-Agent

\- Accept

\- Accept-Language

\- Accept-Encoding



**Заголовки ответа:**

\- Content-Type: text/html

\- Cache-Control

\- Server

\- Date



Дополнительные запросы:

CSS, JS, изображения, шрифты.







 **Ошибочный запрос**

URL: https://en.wikipedia.org/wiki/HTTPdsfdfs  

Метод: GET  

Статус: 404 Not Found  

Причина: страница не существует.



---



 **Задание 2 — Поиск Wikipedia**

Поиск: browser  

Метод: GET  



Query параметры:

\- search=browser — текст поиска

\- title=Special:Search — страница поиска





 **Задание 3 — GitHub**

URL: https://github.com  

Метод: GET  

Статус: 200 OK  



Загружаются:

CSS, JS, изображения, API.







 **Задание 4 — HTTP запросы**



GET:

GET / HTTP/1.1

Host: sandbox.usm.com

User-Agent: Vadim Uzun



POST:

POST /cars HTTP/1.1

Content-Type: application/x-www-form-urlencoded

make=Toyota\&model=Corolla\&year=2020



PUT:

PUT /cars/1 HTTP/1.1

User-Agent: Vadim Uzun

Content-Type: application/json



{

&nbsp;"make": "Toyota",

&nbsp;"model": "Corolla",

&nbsp;"year": 2021

}

