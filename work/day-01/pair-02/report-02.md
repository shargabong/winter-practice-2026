# Зимняя академия · 4 курс · День 01 · Пара 02

**Ссылка Telegram**  
https://example.com/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK**  
https://example.com/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Что сохранилось при переходе и как вы устранили потерю источника?**  
Было utm_sorce, исправлено на utm_source
Запрос pair-02.html в Network показал три метки: utm_source=vk, utm_medium=social, utm_campaign=winter_post. Якорь #evidence в запрос не попал
После внутреннего перехода адрес стал programma.html без меток, но в скрытых полях они сохранились (telegram, social, winter_post)  метки читаются на входе и кладутся в память вкладки
При опечатке utm_sorce страница открывается, но источник приходит (not set), а канал и кампания считались. Потерялся только source
