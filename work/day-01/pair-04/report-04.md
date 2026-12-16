# Зимняя академия · 4 курс · День 01 · Пара 04

**Результат проверки**  
Подтверждено в Realtime

**Репозиторий сайта на GitHub**  
https://github.com/shargabong/ga4-analytics-lab

**Production URL**  
https://ga4-analytics-lab-fawn.vercel.app

**Ссылка Telegram с метками**  
https://ga4-analytics-lab-fawn.vercel.app/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK с метками**  
https://ga4-analytics-lab-fawn.vercel.app/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Проверка трёх файлов и ID**  
Тег GTM-W3TWFM6B вставлен сразу после <head> в index.html, about.html и contacts.html, по одному блоку на файл. В контейнере тег Google Analytics с Measurement ID G-MD0VNJGYCH, триггер Initialization - All Pages. В запросе collect значение tid совпало: G-MD0VNJGYCH

**Что увидели в Realtime? Какие подтверждения отсутствуют?**  
Активных пользователей за 30 минут — 1. Просмотры: About - 3, Home - 3, Contacts - 2. События: page_view 8, scroll 8, user_engagement 5, session_start 1, first_visit 1. Число page_view сходится с суммой просмотров по страницам. Не подтверждено: источник перехода в карточке "Источник, связанный с первым взаимодействием" показывает "Нет данных", хотя utm-метки были в адресе страницы. Сам page_view подтверждён, приём заявки этой проверкой не измеряется

**Что показала проверка? Если нашли ошибку, как изменился результат после исправления?**  
Сначала проверял в Firefox: тег gtm.js загружался, но запросов collect не было, защита браузера блокировала аналитику. После перехода в Chrome запросы collect появились, и по каждой странице пришёл page_view с нужным tid. Просмотров больше трёх, потому что страницы открывались повторно при проверке Network
